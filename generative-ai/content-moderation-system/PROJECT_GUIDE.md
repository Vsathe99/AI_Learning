# Content Moderation and Community Safety Platform

This project is a community application where people publish stories, leave comments, and appeal moderation decisions. The backend checks submitted text before publication. It can approve it, flag it for review, warn the author, remove the content, or recommend an account action. Moderators can inspect decisions, review flagged content, and resolve appeals. The app stores the moderation outcome and the evidence available to the workflow so reviewers can see how a decision was reached.

## Architecture and technology

| Technology | Role in the project |
| --- | --- |
| React, React Router, and Vite | Build and serve the browser app and route users to the community, stories, moderation dashboard, appeals, analytics, and settings. |
| Material UI, Zustand, and Axios | Render the interface, manage client-side state, and call the backend with the user's session token where applicable. |
| Python, FastAPI, Uvicorn, and Pydantic | Run the HTTP API and validate requests and responses. Some agents also use Pydantic schemas to parse Gemini output. |
| LangGraph | Runs a graph of Python functions. Conditional edges choose the next agent from the current status, decisions, and review flags. |
| Gemini through LangChain | Provides topic extraction, contextual analysis, synthesis, and natural-language explanations. Both client fields currently default to `gemini-3.6-flash`. Set `GEMINI_MODEL` to override the model and `GOOGLE_API_KEY` to authenticate. |
| Hugging Face Transformers and PyTorch | Optionally run a local toxicity classifier such as DistilBERT. Keyword and pattern detectors provide a fallback. |
| SQLite | Persists accounts and sessions in `moderation_auth.db`. A separate database, `moderation_data.db`, stores content, stories, comments, agent decisions, user actions, reviews, and appeals. |
| ChromaDB | Stores moderation examples, flagged patterns, and user violation history. It uses a local embedding function for similarity search. |

The browser calls FastAPI. FastAPI creates a [`ContentState`](backend/src/core/models.py#L168) with the text, content ID and type, metadata, author profile, and an initially empty list of decisions. Every agent reads and updates that state. An [`AgentDecision`](backend/src/core/models.py#L154) captures the agent's proposed action, confidence, explanation, flags, recommendations, extracted data, and processing time. The endpoint writes the result to SQLite and uses it to determine whether stories and comments are visible.

The app runs locally with the [frontend on port 3000](http://127.0.0.1:3000/) and the [FastAPI docs on port 8000](http://127.0.0.1:8000/docs). See the [README](README.md#-quick-start) for setup. Gemini is the only external service that requires an API key for this setup. Prompts sent to Gemini can contain submitted text or excerpts and contextual details selected by the agent.

## How content moves through the system

```mermaid
flowchart TD
    A["Submit a story, comment, or other text"] --> B["FastAPI prepares state and starts LangGraph"]
    B --> C{"Eligible for Fast Mode?"}
    C -->|Yes| D["Fast Mode agent makes a single-pass decision"]
    C -->|No| E["Content Analysis"]
    E --> F["Toxicity Detection"]
    F --> G["Policy Violation"]
    G --> H["ReAct synthesizes the agent decisions"]
    E -->|Early stop| P["API records the outcome and visibility"]
    F -->|Early stop| P
    G -->|Immediate removal| P
    H -->|Human review needed| I["HITL checkpoint prepares the case"]
    I --> J["Pending review queue"]
    J -->|Moderator submits decision| K["Resume at HITL checkpoint"]
    K -->|Suspension or ban| L["User Reputation Scoring"]
    K -->|Approve, warn, or remove| M["Action Enforcement"]
    K -->|Escalate| P
    H -->|High-confidence approval branch| M
    H -->|Other automatic paths| L
    L -->|Action required| M
    L -->|Approval or early stop| P
    M --> P
    D --> P
```

Stories normally take the full route. A `story_comment` with at most 200 characters is eligible for Fast Mode under the default configuration. The entry router checks the feature flag, eligible content types, text length, and whether the incoming state requests the full pipeline. Appeals and resumed human reviews have their own entry branches. The graph can end early if analysis or toxicity flags an item for review, or if toxicity or policy sets a removal status. Each arrow in the diagram shows a possible route. [Workflow routing](backend/src/agents/workflow.py)

## What each agent does

| Agent | Inputs and behavior | Output used by the workflow |
| --- | --- | --- |
| [Content Analysis](backend/src/agents/agents.py#L102) | Reads the text and metadata. Runs sentiment and early toxicity checks, asks Gemini to extract topics and related details, and retrieves similar historical cases from ChromaDB. Uses that context to form an initial assessment. | Topics, sentiment, flags, an initial decision, and review indicators. |
| [Toxicity Detection](backend/src/agents/agents.py#L334) | Runs local toxicity and hate-speech detectors and collects harassment signals. Asks Gemini to consider context such as quotations, satire, and educational use. Attempts to parse the reply with a Pydantic schema and has a text-based fallback. | Toxicity score and level, categories, confidence, and a decision to continue, flag, or remove. |
| [Policy Violation](backend/src/agents/agents.py#L548) | Applies policy rules and spam checks using the text and author profile. Gemini explains the assessment. Rule-derived severity drives the agent's action, from approval or warning through flagging or removal. | Policy violations, severity, spam signals, and a decision. |
| [User Reputation Scoring](backend/src/agents/agents.py#L737) | Uses account age, posting history, violations, prior warnings or suspensions, and current case signals to compute a reputation score, tier, and risk. Uses Gemini for a contextual assessment of whether an account-level action is warranted. | Updated reputation information and a recommendation such as approval, warning, removal, suspension, or ban. |
| [Appeal Review](backend/src/agents/agents.py#L927) | Reviews the original text, decision, prior evidence, user history, and the author's appeal. Asks Gemini whether missing context or a false positive warrants changing the original decision. | An outcome to uphold the original action, overturn it, or reduce its severity. The automated appeal route then goes to enforcement. |
| [Action Enforcement](backend/src/agents/agents.py#L1055) | Scans the accumulated decisions in priority order and updates the state for the chosen action. Asks Gemini for a user-facing explanation and stores a moderation example in ChromaDB. | Final status, action and explanation, and flags for content removal or account action. API handlers persist the result. |
| [ReAct Decision Loop](backend/src/agents/agents.py#L1242) | Summarizes the three analysis agents' signals, scores their proposed actions, and evaluates human review triggers. | A consolidated recommendation, confidence, decision summary, and routing information. |
| [HITL Checkpoint](backend/src/agents/agents.py#L1426) | Builds a review packet and sets the case to pending. On resumption, attaches a decision record containing the moderator's action and notes. | A pending case or a decision for the graph to route to reputation scoring, enforcement, or escalation. |
| [Fast Mode](backend/src/agents/agents.py#L1856) | Asks Gemini for a single JSON assessment covering toxicity, policy violations, action, confidence, and reason. A failed or unparseable response flags the content for manual review. | An approval, warning, removal, or flag. This path ends after the Fast Mode node. |

## How the ReAct decision loop works

The active ReAct node performs one **Think → Act → Observe** pass across existing agent decisions. It runs inside LangGraph and differs from the reusable tool-using `ReActLoop` class in [`reasoning.py`](backend/src/agents/reasoning.py), which the submission graph does not call.

1. **Think.** Count votes by action, average the agents' confidence, and collect flags and recommendations. Evaluate human review triggers using those results and the case context. Ask Gemini to summarize the evidence and keep an excerpt of its answer in the decision explanation.
2. **Act.** For each proposed action, add up `agent weight × agent confidence × action priority` across the agents that voted for it. The weights are 0.25 for Content Analysis, 0.35 for Toxicity Detection, and 0.40 for Policy Violation. Priorities run from 1 for approve through 6 for ban. The action with the highest score wins. Its score divided by the maximum priority, capped at 1.0, becomes `react_confidence`. The Python calculation selects the action. Gemini's summary supplies context for the explanation.
3. **Observe.** Record the recommendation, confidence, review triggers, and intended next step. The graph uses the state to choose the actual route. Human review takes precedence when the case is pending. Otherwise the graph can go to reputation scoring or, for an approval meeting the 0.85 ReAct confidence branch, directly to enforcement.

Consensus and confidence are separate signals. Consensus is the fraction of agents that voted for the most common action. The code compares that fraction against `0.67` for moderate consensus and `1.0` for strong consensus. As written, two matching votes out of three fall just below `0.67` and count as weak consensus. [Decision rules and thresholds](backend/src/core/models.py#L428)

## How guardrails affect decisions

The submission graph wraps its agent nodes, including Fast Mode and the HITL checkpoint, with guardrail checks.

```mermaid
flowchart LR
    A["State from previous node"] --> B["Check limits and existing decisions"]
    B --> C["Record warnings and violations"]
    C --> D["Run the agent"]
    D --> E["Check the latest decision against the state"]
    E --> F["Adjust confidence if issues are found"]
    F --> G["Pass updated state to graph routing"]
```

| Check | How it is used |
| --- | --- |
| Iteration limit | The wrapper tracks the number of wrapped steps in the current state and checks it against the configured limit of 10. |
| Estimated cost | Each step is checked using a fixed estimate of USD 0.001 against a USD 1.00 budget. The active wrapper does not accumulate those estimates or use billed token counts, so this check does not cap actual Gemini spending. |
| Hallucination detection | Heuristics look for contradictions with the case state, unsupported claims, confidence/evidence mismatches, and possible fabricated details. After the agent runs, each detected issue reduces the latest decision's confidence by 0.10, down to a floor of 0.10. |
| Consistency | Reviews the accumulated decisions for conflicts and patterns such as several low-confidence decisions. It adds a warning to the workflow state. |

Failed pre-checks are recorded and the agent still runs. The wrapper does not block execution or directly enqueue a human review. A confidence penalty on an analysis agent can affect the later ReAct confidence average and weighted vote, which can in turn change the recommendation or trigger review. The configured agent-call and execution-time fields, along with the separate repeated-state check, are not enforced by this wrapper. [Guardrail implementation](backend/src/ml/guardrails.py) · [Workflow wrapper](backend/src/agents/workflow.py#L292)

## How human review works

**When it triggers.** On the full route, ReAct can request review if the average agent confidence is below 0.70, the votes show weak consensus, the policy severity is high or critical, a user is verified or has at least 10,000 followers, or the case involves sensitive content or a severe first offense. Potential false positives can also trigger review, including detected quotation or satire markers. A ReAct processing error can send a case to the same checkpoint. These triggers apply when the item reaches ReAct. Earlier branches can finish with a different status.

**What the moderator sees.** The checkpoint assembles the submitted text, agent evidence, proposed action, confidence, and trigger reasons. It assigns a priority of low, medium, high, or critical. The graph returns with `pending_human_review`. The API puts the state in an in-memory queue. The queue and review details are served by `GET /api/hitl/queue` and `GET /api/hitl/review/{content_id}`.

**How review resumes.** A moderator sends an action and notes to `POST /api/hitl/review/{content_id}`. The API passes the saved state and moderator input back to the graph, which re-enters at the HITL checkpoint. Approval, warning, and removal route to enforcement. Suspension or ban routes through reputation scoring, and escalation ends the automated run for external follow-up. The API records the review, removes the item from the queue, and updates story or comment visibility based on the moderator's action.

**What to look for in the code.** The HITL queue and LangGraph's `MemorySaver` checkpoints are process-local. Pending HITL state is lost when the backend restarts, even though the content and completed reviews are stored in SQLite. The dashboard's manual review endpoint is a separate path for handling flagged cases, including Fast Mode flags. The repository includes a dedicated queue component, but the current frontend router does not mount it. Enforcement also scans all prior decisions for bans, suspensions, removals, and warnings. A human approval is added to that history without clearing previous punitive decisions, so the enforcement status and the visibility updated by the review endpoint can diverge.

[Review routes](backend/main.py#L1723) · [Resume logic](backend/src/agents/workflow.py#L668) · [Queue component](frontend/src/components/HITLQueue/HITLQueue.jsx) · [Frontend routes](frontend/src/App.jsx)

## Appeals and learning from outcomes

An appeal begins after an existing moderation decision. The frontend sends it to `POST /api/appeals/submit`, which records it as pending. A moderator resolves it through `POST /api/appeals/{appeal_id}/review`. An overturned decision can change the underlying content status and story visibility. The backend also exposes `POST /api/content/appeal`, an alternate route that invokes the Appeal Review agent through LangGraph. [Appeal endpoints](backend/main.py#L1072) · [Moderator resolution](backend/main.py#L1527)

ChromaDB and the learning tracker help the system reuse examples and inspect outcomes. Content Analysis queries similar moderation examples, and Fast Mode and enforcement can store new ones. The graph's learning wrapper records selected toxicity, policy, and ReAct decisions for per-agent tracking. The learning modules can track specific past cases and summarize success or overturn rates by context. This is application-level memory and statistics. The project does not retrain Gemini from moderation decisions. [Vector memory](backend/src/memory/memory.py) · [Learning tracker](backend/src/memory/learning_tracker.py)

## Where to start reading the code

1. [`backend/main.py`](backend/main.py) starts the API, creates the databases and graph, and handles submissions, human review, and appeals.
2. [`backend/src/core/models.py`](backend/src/core/models.py) defines shared state, actions, statuses, and thresholds. [`llm_schemas.py`](backend/src/core/llm_schemas.py) defines the structured responses used by some prompts.
3. [`backend/src/agents/workflow.py`](backend/src/agents/workflow.py) determines which agent runs next. [`agents.py`](backend/src/agents/agents.py) contains the prompts and decisions for each agent.
4. [`backend/src/utils/tools.py`](backend/src/utils/tools.py), [`ml_classifier.py`](backend/src/ml/ml_classifier.py), and [`guardrails.py`](backend/src/ml/guardrails.py) provide local checks used by the agents and the graph.
5. [`frontend/src/App.jsx`](frontend/src/App.jsx) maps the screens. [`frontend/src/services/api.js`](frontend/src/services/api.js) connects them to the backend.
