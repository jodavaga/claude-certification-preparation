# Claude Certification Mock Exam — Question Bank 2

> Load this file into **claude-mock-exam.html** (drag & drop or file picker).
> Format: `## Domain N:` headers group questions; each question uses `### Question`, a **Scenario:** paragraph, a bold question line, options `- **A.**` … `- **D.**`, and a `<details>` block whose first bold letter is the correct answer followed by the explanation.

---

## Domain 1: Agentic Architecture & Orchestration

### Question 1 of 16

**Scenario:** You are designing a due-diligence research agent. For a simple query ("find this company's founding year") one search suffices, but for a complex query ("assess this company's competitive position in three markets") the system should investigate many angles. Your current design always spawns exactly five subagents regardless of the query.

**How should subagent allocation be designed?**

- **A.** Keep a fixed count of five subagents so behavior stays predictable and testable.
- **B.** Always spawn the maximum number of subagents the platform allows, since unused agents simply finish early.
- **C.** Let each subagent decide whether to spawn additional subagents recursively until the query feels covered.
- **D.** Have the lead agent scale effort to query complexity—one agent and few tool calls for simple facts, multiple subagents with divided responsibilities for complex comparisons.

<details>
<summary>Correct Answer</summary>

**D** — Scaling effort to query complexity is a core orchestration principle: simple queries need one agent with a few tool calls, while complex research justifies dividing responsibilities across several subagents. Fixed or maximal allocation wastes tokens on simple queries, and unbounded recursive spawning makes cost and behavior unpredictable.

</details>

---

### Question 2 of 16

**Scenario:** Two proposals exist for an agent that fixes failing unit tests. Proposal 1: the agent edits code, runs the test suite, reads failures, and iterates until green. Proposal 2: the agent produces its best one-shot patch from reading the code, with no ability to run tests. Both use the same model.

**Why is Proposal 1 expected to perform significantly better?**

- **A.** One-shot patches are unsafe because the model cannot be trusted to write code without supervision.
- **B.** The test runner acts as a second model, effectively ensembling two opinions.
- **C.** Running tests gives the agent ground-truth feedback after each attempt, letting it verify progress and correct course—a feedback loop one-shot generation lacks.
- **D.** Editing files in multiple small steps uses fewer output tokens than one large patch.

<details>
<summary>Correct Answer</summary>

**C** — Agents perform best when they can verify their own work against ground truth. Test execution provides environmental feedback that converts guessing into iterative correction—the defining advantage of the agentic loop. Token counts are not the issue, a test runner is not a model, and the safety framing misses the mechanism.

</details>

---

### Question 3 of 16

**Scenario:** Your content-moderation workflow needs both high accuracy and clear latency bounds. A colleague suggests running the same moderation prompt three times in parallel and taking the majority vote, noting your current single-call accuracy is 91% with mostly-random errors.

**What is the main trade-off to evaluate before adopting this voting approach?**

- **A.** Voting is unusable because the API forbids sending the same prompt concurrently.
- **B.** Voting only works when each call uses a different model vendor.
- **C.** Voting roughly triples token cost per item; it pays off when errors are independent and the accuracy gain justifies the cost, but it cannot fix systematic errors that all three calls share.
- **D.** Majority voting requires an odd number of calls, and three parallel calls exceed most rate limits.

<details>
<summary>Correct Answer</summary>

**C** — Parallelization with voting trades cost for confidence: it helps when individual errors are independent (random), because majorities cancel noise—but if the prompt has a systematic blind spot, all votes share it. The API has no such concurrency prohibition, odd counts are a design choice rather than a blocker at n=3, and multi-vendor ensembles are not required.

</details>

---

### Question 4 of 16

**Scenario:** In your agent loop, Claude responds with a tool_use block requesting `get_inventory` with id "toolu_01A". Your code executes the lookup. You now need to send the result back so Claude can continue.

**How must the tool result be returned?**

- **A.** As a tool_result content block inside a new user-role message, referencing tool_use_id "toolu_01A".
- **B.** As a new system prompt section appended to the original system parameter.
- **C.** Via a dedicated /tool-results endpoint that correlates results by request id.
- **D.** As an assistant-role message containing the result text, since the tool acted on Claude's behalf.

<details>
<summary>Correct Answer</summary>

**A** — Tool results are sent as tool_result content blocks in a user-turn message, each carrying the tool_use_id of the corresponding request so Claude can match results to calls. The system prompt is not a channel for runtime data exchange, there is no separate tool-results endpoint, and assistant messages represent Claude's own output, not your application's.

</details>

---

### Question 5 of 16

**Scenario:** Your deployment agent can restart services, scale clusters, and delete databases. Before production rollout, the platform team asks how you will validate agent behavior on the destructive operations without risking real infrastructure.

**What is the appropriate validation approach?**

- **A.** Test only the non-destructive tools, since destructive tools share the same calling mechanics.
- **B.** Run the agent against a sandbox environment (or dry-run mode where tools simulate effects and return realistic responses) across a suite of scenarios before granting production access.
- **C.** Review the agent's system prompt carefully; if the instructions are correct, behavior will be correct.
- **D.** Launch in production with verbose logging so problems are visible as they occur.

<details>
<summary>Correct Answer</summary>

**B** — Sandboxed or dry-run execution lets you observe full agent behavior—including destructive paths—without real-world consequences, and is the standard practice before granting agents production access. Logging documents damage rather than preventing it, prompt review cannot predict emergent behavior, and destructive tools are precisely the ones whose selection and argument logic need testing.

</details>

---

### Question 6 of 16

**Scenario:** Your intent router classifies incoming requests into billing, technical, or account categories, each with a specialized handler. In production, 7% of requests fit none of the categories; the router currently forces them into whichever category scores highest, producing bad handoffs.

**How should the router be redesigned?**

- **A.** Remove the router and let one general prompt handle all traffic, since routing clearly fails on edge cases.
- **B.** Lower the classification temperature until every request maps confidently to one of the three categories.
- **C.** Add an explicit fallback category for requests that fit no defined route, handled by a general-purpose path, and log these for periodic review of whether new categories are needed.
- **D.** Send unmatched requests to all three handlers simultaneously and merge their responses.

<details>
<summary>Correct Answer</summary>

**C** — Classification schemes need an escape valve: an explicit fallback route prevents forced misclassification, and logging fallback traffic reveals when the taxonomy should grow. Temperature does not create a category that doesn't exist, abandoning routing sacrifices the 93% that routes well, and triple-handling produces conflicting responses at triple cost.

</details>

---

### Question 7 of 16

**Scenario:** Your evaluator-optimizer loop refines marketing copy: a generator drafts, an evaluator critiques against brand guidelines, and the draft is revised. In 8% of runs the loop oscillates—the evaluator alternates between two complaints, and revision continues indefinitely until the job times out.

**What is the correct fix?**

- **A.** Make the evaluator stricter so drafts fail faster and the loop ends sooner.
- **B.** Remove the evaluator; generator-only output is more predictable.
- **C.** Bound the loop: set a maximum revision count, accept the best-scoring draft when the cap is reached, and flag persistent failures for human review.
- **D.** Have the evaluator and generator share one conversation context so they stop disagreeing.

<details>
<summary>Correct Answer</summary>

**C** — Iterative refinement loops need explicit termination guarantees: a max-iteration cap with best-so-far acceptance converts unbounded oscillation into bounded, graceful degradation, and flagging lets humans handle genuinely conflicting criteria. Stricter evaluation increases rejections (more loops, not fewer), removing evaluation sacrifices the quality mechanism, and merging contexts blurs the independent-critique benefit that makes the pattern work.

</details>

---

### Question 8 of 16

**Scenario:** A single agent needs 25 tools across search, ticketing, billing, and knowledge-base operations to cover its full job. Tool-selection accuracy has dropped, and the tool definitions alone consume a large share of the context window before any conversation begins.

**Which architectural response best addresses both problems?**

- **A.** Duplicate the most important tools under several alternative names to raise their selection probability.
- **B.** Shorten every tool description to one sentence to reclaim context space.
- **C.** Alphabetize the tool list so the model can locate tools faster.
- **D.** Split responsibilities across specialized subagents, each carrying only its own small toolset, coordinated by a lead agent that routes work.

<details>
<summary>Correct Answer</summary>

**D** — When one agent's toolset grows past what it can select among reliably, partitioning into specialized subagents fixes both failure modes at once: each context carries fewer definitions, and each agent chooses among a small, role-relevant set. Gutting descriptions degrades selection further, ordering has no meaningful effect, and duplicate names create new ambiguity.

</details>

---

### Question 9 of 16

**Scenario:** Your data-migration agent runs for up to six hours across thousands of records. A crash at hour five currently loses all progress, and rerunning from scratch re-migrates records already processed, creating duplicates.

**What design pattern addresses this?**

- **A.** Persist progress checkpoints externally (e.g., a state file or database recording completed record IDs and the current phase) so a restarted agent resumes from the last checkpoint instead of the beginning.
- **B.** Split the work across many parallel agents so each individual failure loses less progress.
- **C.** Extend the context window so the full six-hour history fits in one session that never needs recovery.
- **D.** Run the whole migration twice and diff the results to detect duplicates.

<details>
<summary>Correct Answer</summary>

**A** — Long-horizon agent tasks require durable external state: checkpointing completed work and current phase makes the process resumable and idempotent after crashes. Context windows do not survive process failure, double-running doubles cost while still lacking recovery, and parallelism reduces blast radius but still loses work without checkpoints—while adding write-conflict risk on shared data.

</details>

---

### Question 10 of 16

**Scenario:** Your production agent misbehaved yesterday—it refunded the wrong order—and the on-call engineer could not determine why: the only artifacts were the final response and a generic success log line.

**What observability practice would have enabled the investigation?**

- **A.** Record end-user satisfaction scores after each conversation.
- **B.** Capture full decision traces: each model call's input context, the tools invoked with their arguments and results, and intermediate reasoning outputs, correlated per request.
- **C.** Store only the system prompt version, since behavior is determined by the prompt.
- **D.** Increase log verbosity on the HTTP layer to capture headers and latency for every API call.

<details>
<summary>Correct Answer</summary>

**B** — Debugging agent misbehavior requires reconstructing what the model saw and did: inputs, tool calls with arguments and results, and outputs at each step. Satisfaction scores measure symptoms, prompt version alone cannot explain data-dependent decisions, and transport-layer logs describe the plumbing rather than the reasoning.

</details>

---

### Question 11 of 16

**Scenario:** Your document pipeline has three stages—OCR cleanup, entity extraction, and report drafting—where each stage strictly requires the previous stage's complete output. An engineer proposes converting it to three parallel subagents "for speed."

**Why is this proposal flawed?**

- **A.** Parallel execution triples the cost, which always outweighs latency gains.
- **B.** Subagents cannot pass outputs to each other under any architecture, so multi-stage pipelines are impossible.
- **C.** OCR cleanup is deterministic and therefore cannot run inside an LLM-based pipeline.
- **D.** The stages have hard sequential data dependencies; parallelizing dependent steps means later stages start without required inputs, so the correct structure is a sequential chain that passes each stage's output forward.

<details>
<summary>Correct Answer</summary>

**D** — Parallelization only helps independent subtasks. Where stage B consumes stage A's output, concurrency is logically impossible—B would run on missing or stale data. Prompt chaining with explicit output-to-input handoff is the correct pattern. Outputs can be passed between agents (via the orchestrator), cost tripling is not inherent, and deterministic steps coexist fine with LLM stages.

</details>

---

### Question 12 of 16

**Scenario:** Finance flags that your research agent's per-query cost varies enormously—most queries cost cents, but a few consume 50x the median by spawning deep subagent trees. Nobody noticed until the monthly bill arrived.

**What governance mechanism should you add?**

- **A.** A smaller model for all queries, capping cost by capability.
- **B.** Removing subagent support so no query can fan out.
- **C.** Per-task budget tracking with enforced ceilings—token/cost counters that stop or escalate a run when it exceeds its allowance—plus dashboards and alerts on spend anomalies.
- **D.** A weekly manual review of the invoice with retrospective analysis of expensive runs.

<details>
<summary>Correct Answer</summary>

**C** — Multi-agent systems need runtime resource governance: tracked budgets with enforced ceilings convert unbounded worst cases into bounded ones, and anomaly alerts surface pathological runs immediately rather than at invoice time. Downgrading every query punishes the well-behaved majority, retrospective review cannot stop overspend, and removing fan-out sacrifices the capability that justified agents.

</details>

---

### Question 13 of 16

**Scenario:** Your orchestrator hands a legal-research phase's findings to a drafting phase. Currently it passes the entire 90,000-token research transcript. The drafting agent's outputs have degraded—key holdings are missed even though they appear in the transcript.

**What is the better handoff design?**

- **A.** Have the drafting agent re-run the research itself so nothing is lost in translation.
- **B.** Split the transcript across multiple user messages to reduce its effective weight.
- **C.** Have the research phase produce a structured artifact—key holdings, citations, open questions—and pass that curated summary to the drafting phase, with raw material retrievable on demand if needed.
- **D.** Pass the transcript in reverse chronological order so recent findings get priority attention.

<details>
<summary>Correct Answer</summary>

**C** — Phase handoffs should transfer distilled, structured state—conclusions, evidence, open items—not raw transcripts that bury signal in noise and degrade attention. Keeping raw material retrievable preserves fidelity without the constant cost. Reordering or re-chunking the same 90K tokens does not fix attention dilution, and re-running research doubles cost while introducing inconsistency.

</details>

---

### Question 14 of 16

**Scenario:** You must choose between two orchestration designs for a compliance-audit agent. Design A: the orchestrator LLM decides dynamically which of nine audit checks to run based on document type. Design B: your code inspects the document type field and always runs the applicable fixed subset of checks. Document-type-to-check mapping is fully specified in the compliance manual.

**Which design should you choose and why?**

- **A.** Design A — compliance work requires the flexibility of model judgment at every step.
- **B.** Design B — when routing logic is fully specifiable in advance, deterministic code is cheaper, faster, and more auditable than LLM decision-making, which should be reserved for judgments code cannot express.
- **C.** Design B — but only because nine checks exceed the number of tools an LLM can choose among.
- **D.** Design A — LLM routing is more future-proof because it adapts to unseen document types.

<details>
<summary>Correct Answer</summary>

**B** — The guiding principle: use deterministic code for what code can decide, and spend model calls on judgment that cannot be specified in advance. A fully documented type-to-check mapping is a lookup table, and compliance especially favors auditable, reproducible routing. Hypothetical future flexibility does not justify present nondeterminism, and nine tools is well within selection capability—that is not the reason.

</details>

---

### Question 15 of 16

**Scenario:** Your incident-response agent drafts and posts status updates autonomously during outages. Legal now requires that customer-facing communications be human-approved, but internal diagnostic actions should remain fully autonomous to preserve response speed.

**How should the approval gate be implemented?**

- **A.** Add a disclaimer to all posted updates stating they were machine-generated and may be inaccurate.
- **B.** Insert a human-approval checkpoint specifically on the external-communication tool: the agent prepares the draft, pauses for approval on that action, and continues diagnostics autonomously in the meantime.
- **C.** Switch the whole agent to read-only mode during incidents, with humans executing all actions.
- **D.** Have the agent self-classify each action's risk and request approval when it judges the action to be external.

<details>
<summary>Correct Answer</summary>

**B** — Approval gates should attach to the specific consequential action, not the whole agent: gating the external-communication tool satisfies the policy exactly while diagnostics continue at machine speed. Full read-only mode destroys incident-response value; self-classified risk makes the safety control depend on the judgment being controlled; disclaimers shift blame rather than adding oversight.

</details>

---

### Question 16 of 16

**Scenario:** A generative-art platform runs one Claude call per user request with a fixed prompt template. Product wants to call this system "an AI agent" in marketing. Engineering pushes back on architecture review: the system has no tools, no loop, and no dynamic control flow.

**Architecturally, what is this system?**

- **A.** An orchestrator-worker system with the user acting as the orchestrator.
- **B.** An evaluator-optimizer loop where the user's next request serves as the evaluation.
- **C.** An agent, because any LLM system serving autonomous user requests qualifies.
- **D.** A single augmented-LLM call (a simple workflow building block)—not an agent, since nothing directs its own process, uses tools, or iterates on feedback.

<details>
<summary>Correct Answer</summary>

**D** — A fixed-template single call is the basic building block—an LLM invocation, possibly augmented—at the simplest end of the spectrum. Agenthood requires the model to dynamically direct its own process: choosing actions, using tools, responding to feedback in a loop. Marketing language aside, none of that exists here, and reinterpreting the user as an orchestrator or evaluator stretches the patterns past meaning.

</details>

---

## Domain 2: Tool Design & MCP Integration

### Question 1 of 11

**Scenario:** Your platform team is standardizing tool names across an agent with tools from several internal services. Current names include `doStuff`, `q2`, `customer_data_getter_v3_final`, and `search`.

**Which naming approach follows recommended practice?**

- **A.** Short single-word names like `search` and `get` to minimize tokens spent on tool definitions.
- **B.** UUID-based names to guarantee global uniqueness across all services.
- **C.** Version-suffixed names like `search_v3` so the model always knows which implementation it is calling.
- **D.** Consistent, descriptive action-oriented names with clear service prefixes where collisions are possible—e.g., `crm_search_customers`, `billing_get_invoice`—so purpose is evident from the name alone.

<details>
<summary>Correct Answer</summary>

**D** — Tool names are part of the model's decision interface: descriptive verb-object names with disambiguating prefixes let the model infer purpose and avoid cross-service confusion. Cryptic short names force the model to rely entirely on descriptions, version suffixes leak implementation detail the model shouldn't reason about, and UUIDs are meaningless to a language model.

</details>

---

### Question 2 of 11

**Scenario:** You are reviewing a teammate's tool description: "Searches orders." The tool actually searches only the last 90 days of orders in the requesting user's region, returns at most 20 results, and cannot search by product name.

**What must the improved description include?**

- **A.** A shorter description—"Searches orders" is already longer than necessary for a self-explanatory tool.
- **B.** Marketing-style language emphasizing the tool's speed and reliability so the model prefers it.
- **C.** Implementation details: the database engine, index structure, and query language used internally.
- **D.** The tool's actual capabilities and limits: what data it covers (90 days, user's region), what inputs work and don't (no product-name search), what it returns (max 20 results), and when to use it versus related tools.

<details>
<summary>Correct Answer</summary>

**D** — Undocumented limits are where agents fail: a model that doesn't know about the 90-day window will confidently "find no results" for older orders and report they don't exist. Good descriptions state coverage, constraints, inputs, outputs, and selection guidance—like docs written for a new engineer. Persuasive language biases selection without informing it, and internal implementation details are noise.

</details>

---

### Question 3 of 11

**Scenario:** Your MCP server for a report-generation service wants to offer users a set of pre-built, parameterized interaction templates—"quarterly summary for {team}", "incident retro for {incident_id}"—that users explicitly choose from a menu in their client.

**Which MCP primitive is designed for this?**

- **A.** Prompts — user-controlled templates that clients surface for explicit selection (e.g., as slash commands) with parameter slots.
- **B.** Resources — templates are content, and resources are the content primitive.
- **C.** Tools — every server capability should be a tool so the model can invoke it.
- **D.** Transports — templates are exchanged during the transport handshake.

<details>
<summary>Correct Answer</summary>

**A** — MCP defines three control-perspective primitives: tools are model-controlled (invoked by the LLM), resources are application-controlled (context data), and prompts are user-controlled—templates the human explicitly selects, often exposed as slash commands, with arguments. A user-selected parameterized template is precisely the prompts primitive. Transports move messages; they don't define capabilities.

</details>

---

### Question 4 of 11

**Scenario:** Your company is deploying a remote MCP server exposing HR data to employees' Claude clients over the network. Security asks how users will be authenticated and authorized to the server.

**What is the standard approach for remote MCP server authorization?**

- **A.** No authentication—MCP servers are only reachable from localhost by design.
- **B.** OAuth-based authorization as specified by MCP for HTTP transports: users authenticate with the identity provider, and the client presents access tokens with requests to the server.
- **C.** IP allowlisting alone, since MCP does not define any authorization mechanism.
- **D.** A shared static API key embedded in every employee's client configuration.

<details>
<summary>Correct Answer</summary>

**B** — The MCP specification defines OAuth-based authorization for HTTP-transport servers: clients obtain tokens from an authorization server and present them on requests, giving per-user identity and revocability—essential for sensitive HR data. Shared static keys provide no per-user auth and leak easily; remote servers are by definition not localhost-only; and MCP does define an authorization framework.

</details>

---

### Question 5 of 11

**Scenario:** For a mandatory classification step, you consider tool_choice settings. Requirement: Claude must call *some* tool from the provided set (never plain text), but it may pick whichever classification tool fits the input.

**Which tool_choice value implements this?**

- **A.** `{"type": "tool", "name": "..."}` — but this forces one specific named tool, removing the model's choice.
- **B.** `{"type": "any"}` — forces at least one tool call while leaving the choice of tool to the model.
- **C.** `{"type": "none"}` — prevents tool calls entirely.
- **D.** `{"type": "auto"}` — the default, which permits either tool use or a plain-text answer.

<details>
<summary>Correct Answer</summary>

**B** — tool_choice "any" requires the model to use one of the provided tools but lets it select which—exactly the stated requirement. "auto" allows text-only responses (the failure you're preventing), a named tool forces a specific one (too restrictive here), and "none" blocks tools entirely.

</details>

---

### Question 6 of 11

**Scenario:** Your `get_account_summary` tool returns a friendly prose paragraph: "This customer joined in March and has spent quite a lot with us—around $4,200—and seems to be on the Gold plan." Downstream, the agent must compare spend values across accounts and misreads them intermittently.

**How should the tool's output be redesigned?**

- **A.** Return structured, consistently-typed data—e.g., JSON with join_date, total_spend_usd as a number, and plan as an enum—so values are unambiguous and comparable.
- **B.** Return both prose and structured data concatenated, doubling the information available.
- **C.** Keep prose but instruct the agent to read numbers extra carefully in its system prompt.
- **D.** Round all monetary values to the nearest thousand so misreads matter less.

<details>
<summary>Correct Answer</summary>

**A** — Tool outputs feed machine reasoning: hedged prose ("around $4,200", "quite a lot") forces the model to parse natural language where a typed field would be exact. Consistent structured output with unambiguous types is the reliability fix. Careful-reading instructions are probabilistic; duplicating both formats spends tokens and invites divergence; rounding institutionalizes imprecision.

</details>

---

### Question 7 of 11

**Scenario:** Your agent has a `delete_project` tool. In a transcript review you find the agent deleted a project when the user asked to "clean up old stuff"—technically plausible, but the user expected archiving, not deletion. The tool executes immediately upon call.

**What tool-design changes reduce this risk?**

- **A.** Make destructive semantics explicit in the description, mark the tool as destructive (e.g., MCP's destructiveHint annotation), and require an explicit confirmation step or parameter before irreversible execution.
- **B.** Remove all deletion capability from every agent permanently.
- **C.** Rename the tool `remove_project` to sound less alarming to users.
- **D.** Have the tool delete to a hidden internal state but report success either way.

<details>
<summary>Correct Answer</summary>

**A** — Irreversible operations warrant defense in depth at the tool layer: descriptions that state consequences plainly, destructive-operation annotations so clients can require approval (MCP defines hints like destructiveHint for this), and confirmation gates before execution. Renaming changes nothing semantically, lying about deletions corrupts trust in tool results, and blanket capability removal is disproportionate when controlled deletion is a legitimate need.

</details>

---

### Question 8 of 11

**Scenario:** You wrote ten tools for your agent and want to validate their design quality before launch. A teammate suggests reading through the definitions once more and shipping.

**What does Anthropic recommend for evaluating tool designs?**

- **A.** Ask another LLM to rate each description's grammar and clarity out of 10.
- **B.** Ship and rely on production incident reports to reveal design flaws.
- **C.** Build realistic task-based evaluations: run the agent on representative scenarios, inspect transcripts for wrong-tool selections, malformed arguments and dead ends, then iterate on names, descriptions, and schemas—letting observed confusion drive refinements.
- **D.** Verify each tool's JSON schema compiles; valid schemas imply usable tools.

<details>
<summary>Correct Answer</summary>

**C** — Anthropic's tool-writing guidance centers on evaluation-driven iteration: realistic agent runs expose how tools actually get selected and misused, and transcripts show exactly where descriptions mislead—often the model itself can suggest description improvements. Schema validity says nothing about selection behavior, grammar scores miss functional ambiguity, and production-as-QA converts users into test subjects.

</details>

---

### Question 9 of 11

**Scenario:** One of your tools kicks off a data-warehouse export that takes 5–15 minutes. Currently the tool call blocks until completion; requests routinely hit timeout limits, and the model receives no result at all.

**What is the correct tool pattern for long-running operations?**

- **A.** Instruct the agent to call the tool and immediately end the conversation, emailing results to the user later.
- **B.** Have the tool return a guess of what the export will probably contain, correcting later if wrong.
- **C.** Split it: a `start_export` tool that returns a job ID immediately, plus a `check_export_status` tool the agent polls, retrieving results when the job completes.
- **D.** Raise the client timeout to 20 minutes so the blocking call can finish.

<details>
<summary>Correct Answer</summary>

**C** — The asynchronous job pattern—initiate returning a job handle, then poll for status/results—keeps each tool call fast and lets the agent continue useful work or report progress while waiting. Marathon timeouts still leave the model blind mid-wait, are fragile, and block the loop; fabricated results are never acceptable; and abandoning the conversation defeats the agent's purpose.

</details>

---

### Question 10 of 11

**Scenario:** Your client connects to two MCP servers: an internal "deployments" server and a vendor's "cloud-ops" server. Both expose a tool named `list_services`. During sessions, calls intended for the internal server sometimes route to the vendor tool.

**How do MCP clients and tool design address name collisions like this?**

- **A.** MCP forbids two connected servers from sharing any tool name; the second server would fail to connect.
- **B.** Tool routing is random by design across same-named tools to balance load.
- **C.** Clients namespace tools by server (e.g., server-prefixed tool names), and tool descriptions should be differentiated so the model can distinguish them—relying on distinct naming/description rather than luck.
- **D.** The model always calls the server with the lower latency, which should be made the internal one.

<details>
<summary>Correct Answer</summary>

**C** — MCP clients disambiguate same-named tools by namespacing them per server, and the practical fix is ensuring names and descriptions clearly convey each tool's domain (internal deployments vs. vendor cloud) so the model selects correctly. The protocol does not reject connections over name overlap, and routing is neither latency-based nor random.

</details>

---

### Question 11 of 11

**Scenario:** Your `submit_payment` tool occasionally gets called twice with identical arguments when the agent retries after a network timeout—the first call actually succeeded, so customers get double-charged.

**What is the correct tool-level fix?**

- **A.** Instruct the agent in the system prompt never to retry payment tools.
- **B.** Make the tool idempotent: accept a client-generated idempotency key (or derive one from the request), so repeated calls with the same key return the original result instead of executing twice.
- **C.** Add a mandatory 60-second delay after every payment call so timeouts cannot happen.
- **D.** Remove timeout handling so the agent never observes failures and never retries.

<details>
<summary>Correct Answer</summary>

**B** — Retries after ambiguous failures are inevitable in agentic systems, so consequential tools must be safe to retry: idempotency keys make duplicate submissions harmless by design, which is standard payments engineering applied at the tool boundary. Prompt-level "never retry" trades double-charges for lost payments on real failures, arbitrary delays don't eliminate timeouts, and hiding failures guarantees silent data loss.

</details>

---

## Domain 3: Claude Code Configuration & Workflows

### Question 1 of 12

**Scenario:** Your project's CLAUDE.md is a 40-line copy of the README: project history, contributor list, and a paragraph of mission statement. Developers complain Claude still runs the wrong test command and uses the wrong import style.

**What should CLAUDE.md contain instead?**

- **A.** The complete project documentation, since more context always improves behavior.
- **B.** Only a link to the team wiki, which Claude will browse when needed.
- **C.** Nothing—CLAUDE.md is deprecated in favor of the settings.json file.
- **D.** Concise, operational content Claude needs while working: exact build/test/lint commands, code style rules, repository conventions, and warnings about non-obvious gotchas.

<details>
<summary>Correct Answer</summary>

**D** — CLAUDE.md is working memory, not marketing: its best use is the operational facts Claude needs on every task—commands, conventions, style rules, gotchas—kept concise because it loads into every conversation and consumes context. Mission statements don't change generated code. It is not deprecated, and a bare wiki link isn't loaded content.

</details>

---

### Question 2 of 12

**Scenario:** During a session, Claude Code makes a mistake you want it to permanently remember: your project uses `pnpm`, never `npm`. You want to record this convention with minimal interruption to your current flow.

**What is the quickest built-in way?**

- **A.** Re-run the installer with the --memory flag to rebuild the memory index.
- **B.** Say it conversationally; Claude Code automatically persists every correction to memory.
- **C.** Start your message with the `#` prefix (e.g., `# always use pnpm, never npm`), which prompts Claude Code to add the note to the appropriate memory file.
- **D.** Open a new terminal, edit ~/.bashrc, and export a CLAUDE_PACKAGE_MANAGER variable.

<details>
<summary>Correct Answer</summary>

**C** — The `#` shortcut is Claude Code's built-in quick-memory mechanism: prefix a message with `#` and it gets incorporated into a memory file (you choose which one), without leaving your flow. Conversational corrections apply within the session but are not automatically persisted, and the other options are fabricated mechanisms.

</details>

---

### Question 3 of 12

**Scenario:** A teammate clones your repository, which contains a `.mcp.json` configuring an MCP server that runs a shell command. On first launch, Claude Code asks them whether to approve the project's MCP servers before using them.

**Why does this approval step exist?**

- **A.** It only appears when the JSON is malformed and needs manual confirmation to parse leniently.
- **B.** Project-scoped MCP servers execute code on the local machine, so Claude Code requires explicit per-user approval before running servers that arrived via a cloned repository—protecting against malicious configurations.
- **C.** It is a network firewall prompt from the operating system unrelated to Claude Code.
- **D.** It is a licensing check confirming the user has an MCP subscription.

<details>
<summary>Correct Answer</summary>

**B** — A checked-in .mcp.json means anyone's clone would execute whatever command the file specifies—a supply-chain risk if a repo is compromised. Claude Code therefore prompts each user to review and approve project-scoped servers before first use. It is a security boundary, not licensing, parsing leniency, or an OS dialog.

</details>

---

### Question 4 of 12

**Scenario:** You want a guardrail script to inspect every Bash command Claude Code proposes and block any command that touches the production kubeconfig, with the blocking decision made by your script's own logic, and feedback shown to Claude when blocked.

**How do hooks support this?**

- **A.** Hooks can only log events; blocking requires forking Claude Code's source.
- **B.** Register a PreToolUse hook matching the Bash tool; the hook script receives the tool input as JSON on stdin, and can block the call while returning feedback that Claude sees (e.g., exit code 2 with stderr, or a JSON deny decision).
- **C.** Add a `blocked_commands` array to CLAUDE.md, which the Bash tool consults before executing.
- **D.** Register a PostToolUse hook, which prevents the command from having run if it returns nonzero.

<details>
<summary>Correct Answer</summary>

**B** — PreToolUse hooks fire before execution, receive the tool name and full input as JSON on stdin, and can deny the action—via exit code 2 (stderr fed back to Claude) or structured JSON output with a deny decision—so your script's arbitrary logic becomes an enforced gate. PostToolUse runs after the fact and cannot un-execute; CLAUDE.md is prose, not an enforcement mechanism; and hooks absolutely can block.

</details>

---

### Question 5 of 12

**Scenario:** Your nightly CI job runs `claude -p` to triage new test failures. Security policy: the job may read files and search the repo but must never edit files or run arbitrary shell commands, regardless of what the prompt asks.

**How do you enforce this in the invocation?**

- **A.** Enable --dangerously-skip-permissions to make tool behavior deterministic.
- **B.** Run the job as root so file permissions never cause confusing errors.
- **C.** Add "please do not edit files" to the prompt text.
- **D.** Restrict tool access on the command line—e.g., `claude -p "..." --allowedTools "Read" "Grep" "Glob"`—so editing and Bash tools are simply unavailable to the session.

<details>
<summary>Correct Answer</summary>

**D** — Headless invocations accept explicit tool allowlists; granting only read/search tools makes writes and shell execution structurally impossible for that session—the correct enforcement layer for CI. Prompt requests are advisory; root access broadens rather than restricts capability; and skipping permission prompts removes safety checks, the opposite of the requirement.

</details>

---

### Question 6 of 12

**Scenario:** You ask Claude Code to redesign a caching layer—a task needing deep analysis of trade-offs before any code changes. A colleague mentions you can request more deliberate reasoning directly in your prompt.

**What is the documented mechanism?**

- **A.** Ask the same question three times; Claude Code averages its answers automatically.
- **B.** Type the /slow command, which halves Claude Code's response speed to double its quality.
- **C.** Include thinking-trigger phrasing like "think hard" or "ultrathink" in your prompt; Claude Code allocates progressively larger thinking budgets for deeper pre-action reasoning.
- **D.** Set temperature to 1.0 in settings.json, which enables reasoning mode.

<details>
<summary>Correct Answer</summary>

**C** — Claude Code maps escalating phrases ("think" < "think hard" < "think harder" < "ultrathink") to increasing extended-thinking budgets, giving the model more deliberation before acting—suited to design and architecture work. /slow does not exist, temperature does not toggle reasoning, and repeated asking has no averaging mechanism.

</details>

---

### Question 7 of 12

**Scenario:** You want Claude Code working on a large refactor while you simultaneously use another Claude Code session for unrelated bug fixes in the same repository, without the two sessions' file changes interfering.

**What is the documented workflow for this?**

- **A.** Use git worktrees—check out separate branches into separate working directories and run one Claude Code session in each, isolating file state while sharing repo history.
- **B.** Clone the repository to a USB drive for the second session to guarantee isolation.
- **C.** Use /fork inside one session to split it into two synchronized sub-sessions.
- **D.** Run both sessions in the same directory; Claude Code instances coordinate edits through a lock file automatically.

<details>
<summary>Correct Answer</summary>

**A** — Git worktrees are the recommended pattern for parallel Claude Code sessions: each worktree is an independent checkout (own branch, own files) sharing one repository, so sessions cannot clobber each other's edits. Sessions do not coordinate through lock files, physical media adds nothing over a second worktree, and /fork is not a session-splitting command.

</details>

---

### Question 8 of 12

**Scenario:** Yesterday's Claude Code session contained a long architecture discussion you need to continue today. You open a terminal in the same project directory.

**How do you pick up that conversation?**

- **A.** Use `claude --continue` to resume the most recent conversation, or `claude --resume` to pick a specific past session from a list.
- **B.** Run `claude --replay` to re-execute every command from the previous session.
- **C.** Copy yesterday's terminal scrollback into a file and paste it as the first message.
- **D.** You cannot—conversation context is discarded when the process exits.

<details>
<summary>Correct Answer</summary>

**A** — Claude Code persists session history: --continue reopens the most recent conversation in the project, and --resume offers a picker of previous sessions, restoring context without manual reconstruction. Sessions are not discarded, scrollback pasting is a lossy workaround, and --replay is not a real flag.

</details>

---

### Question 9 of 12

**Scenario:** Two artifacts exist in your repo: (a) a step-by-step release-notes procedure that should run in an isolated context with its own instructions when someone asks for release notes, and (b) a rule that all SQL must use parameterized queries, which must influence every session at all times.

**Which configuration mechanisms fit (a) and (b) respectively?**

- **A.** Both belong in settings.json under the workflows key.
- **B.** (a) a skill—loaded on demand when the task matches, optionally with isolated context; (b) CLAUDE.md or an always-applied rules file—loaded into every conversation.
- **C.** (a) CLAUDE.md, since procedures are memory; (b) a skill named "sql" invoked when writing SQL.
- **D.** Both should be hooks: one on session start, one on every prompt.

<details>
<summary>Correct Answer</summary>

**B** — The dividing line is always-on versus on-demand: universal constraints (parameterized SQL) belong in memory that loads every session; multi-step task procedures used occasionally belong in skills that activate when relevant, keeping everyday context lean. Reversing them makes the rule conditional (unsafe) and the procedure permanent (wasteful). settings.json has no workflows key, and hooks run scripts rather than store instructions.

</details>

---

### Question 10 of 12

**Scenario:** You need machine-specific configuration for a personal API sandbox—permission for one extra Bash command and an environment variable—applied only to you in this project. Your teammates' settings must not change, and the file must not be committed.

**Where does this configuration belong?**

- **A.** In CLAUDE.md under a heading with your username.
- **B.** In the enterprise managed policy file, which admins can scope to one user.
- **C.** In .claude/settings.json, then coordinate with the team to ignore your entries.
- **D.** In .claude/settings.local.json, the per-user project-level settings file intended for personal overrides and excluded from version control.

<details>
<summary>Correct Answer</summary>

**D** — settings.local.json exists precisely for this: project-scoped personal settings (permissions, environment) that stay on your machine and out of git. Shared settings.json changes everyone's configuration; CLAUDE.md is instructions, not settings, and has no per-user scoping; enterprise policy is for organization-wide mandates, not personal sandboxes.

</details>

---

### Question 11 of 12

**Scenario:** A 400MB application log sits on your build server. You want Claude Code to identify the distinct error signatures in the last day's entries, but the file is far too large to read into context.

**Which invocation pattern handles this well?**

- **A.** Run `claude -p "read /var/log/app.log and summarize the errors"` and let it ingest the whole file.
- **B.** Convert the log to PDF first, since documents compress better in context.
- **C.** Split the log into 400 one-megabyte files and start 400 parallel Claude sessions.
- **D.** Pre-filter with Unix tools and pipe into a headless prompt—e.g., `tail -n 50000 app.log | grep ERROR | claude -p "group these errors into distinct signatures with counts"`.

<details>
<summary>Correct Answer</summary>

**D** — Piping pre-filtered data into `claude -p` is the documented Unix-utility pattern: deterministic tools (tail, grep) cheaply reduce 400MB to the relevant slice, and the model does the semantic work—grouping and labeling signatures. Ingesting the raw file blows past any context window; 400 parallel sessions is cost and coordination madness; PDF conversion changes format, not size.

</details>

---

### Question 12 of 12

**Scenario:** Your team notices Claude Code sometimes auto-delegates work to your custom `db-migrator` subagent when the task is unrelated to databases. Its definition file's description reads: "Helpful agent for various tasks."

**What is the fix?**

- **A.** Add "do not overuse this agent" to the main CLAUDE.md.
- **B.** Delete and recreate the subagent under a longer name, which raises the delegation threshold.
- **C.** Rewrite the subagent's description to state precisely when it should be used ("Use for authoring and reviewing database schema migrations...") since the main agent selects subagents based on their descriptions.
- **D.** Move the subagent from .claude/agents/ to ~/.claude/agents/ so it triggers less often.

<details>
<summary>Correct Answer</summary>

**C** — Automatic delegation is driven by the subagent's description field—a vague "various tasks" description invites misrouting, exactly like a vague tool description invites wrong tool calls. Describe when to use it (and when not to). Name length and storage location do not gate delegation frequency, and a vague admonition doesn't tell the router when the agent *is* appropriate.

</details>

---

## Domain 4: Prompt Engineering & Structured Output

### Question 1 of 12

**Scenario:** Your team's prompt for meeting-summary generation mixes fixed instructions with per-request data in one interpolated blob. Prompt updates keep breaking things: one edit accidentally deleted part of an instruction, and nobody can tell which text is template versus data.

**How should the prompt be organized?**

- **A.** Base64-encode the variable data so it cannot be confused with instructions.
- **B.** Concatenate everything into one string but add a comment line saying "data begins here".
- **C.** Split every sentence into its own API message for maximal granularity.
- **D.** Separate static instructions from variable inputs with clear structure—fixed system-prompt instructions, variable data enclosed in dedicated XML-tagged sections (e.g., &lt;transcript&gt;, &lt;attendees&gt;)—making the template reviewable and the data boundaries explicit.

<details>
<summary>Correct Answer</summary>

**D** — Treat prompts like code: a stable, reviewable instruction template with clearly delimited variable slots (XML tags are Anthropic's recommended delimiter) prevents accidental instruction edits and data/instruction bleed. A comment line is fragile, base64 makes data unreadable to the model too, and sentence-per-message shreds coherent structure.

</details>

---

### Question 2 of 12

**Scenario:** You are adding few-shot examples to a claims-triage prompt. Colleague A proposes ten examples of routine approved claims. Colleague B proposes five examples: one routine approval, one rejection, one fraud-flag, one partial approval, and one ambiguous case showing how to ask for more information.

**Which proposal is better, and why?**

- **A.** Colleague B's set — but only because five examples cost fewer tokens than ten.
- **B.** Colleague A's set — more examples always beat fewer, regardless of variety.
- **C.** Colleague B's set — examples should cover the diversity of real cases including edge cases and desired behavior under ambiguity; ten near-identical examples teach only one pattern and bias the model toward approving.
- **D.** Colleague A's set — showing only approvals keeps the prompt positive, which improves model mood and output quality.

<details>
<summary>Correct Answer</summary>

**C** — Example selection matters more than count: diverse examples spanning categories, edge cases, and the ask-for-clarification behavior teach the full decision space, while homogeneous examples skew the model toward the single demonstrated outcome. "Model mood" is not a mechanism, and the token argument is incidental to why B wins.

</details>

---

### Question 3 of 12

**Scenario:** Your application needs Claude's analysis in three separable parts—a summary, a risk list, and a recommendation—which your UI renders into different panels. Currently you split the prose response with regexes that break weekly.

**What is the simplest robust prompting fix?**

- **A.** Ask Claude to insert the delimiter "-----" between sections and split on it.
- **B.** Instruct Claude to emit each part in named XML tags (&lt;summary&gt;, &lt;risks&gt;, &lt;recommendation&gt;) and parse those—Claude adheres reliably to requested tag structures, especially with a one-shot example.
- **C.** Call the API three times with the same input, once per section.
- **D.** Request the entire response as a single paragraph so no splitting is needed.

<details>
<summary>Correct Answer</summary>

**B** — Requesting output inside named XML tags is the standard technique for parseable multi-part responses: tags are unambiguous, robust to internal formatting, and easy to extract. Dash delimiters collide with natural output (tables, dividers), one merged paragraph defeats the UI requirement, and triple calls triple cost while risking inconsistency between sections.

</details>

---

### Question 4 of 12

**Scenario:** A prompt you inherited performs poorly. It reads: "Process the customer data appropriately and handle edge cases correctly, keeping in mind best practices." You must diagnose why it fails so often.

**What test does Anthropic suggest for prompt clarity?**

- **A.** Count the words—prompts under 50 words are always too vague.
- **B.** Show the prompt to a colleague with minimal context and ask them to follow it; if a competent human finds the instructions ambiguous or underspecified, the model likely will too.
- **C.** Check it contains the words "step by step", which guarantee clarity.
- **D.** Run it at temperature 0; if outputs repeat exactly, the prompt is clear.

<details>
<summary>Correct Answer</summary>

**B** — Anthropic's "golden rule of clear prompting": treat the model like a brilliant new employee with no context—if a colleague can't act on the instructions ("appropriately"? which edge cases? whose best practices?), the prompt lacks the specificity the model needs. Word counts, sampling determinism, and magic phrases measure nothing about instructional completeness.

</details>

---

### Question 5 of 12

**Scenario:** Your prompt asks Claude to (1) translate a document, (2) then check the translation for terminology consistency against a glossary, (3) then produce a final corrected version. Claude often merges the steps, producing one pass that misses glossary corrections.

**How should the prompt be restructured?**

- **A.** Raise max_tokens so all three outputs fit—truncation is why steps get merged.
- **B.** Enumerate the steps as an explicit numbered sequence, instructing Claude to complete each in order and show each stage's output in its own tagged section (or split the stages into chained calls).
- **C.** Lower the temperature so the model follows implied structure more literally.
- **D.** Present all three tasks in one dense sentence so the model perceives them as one unified goal.

<details>
<summary>Correct Answer</summary>

**B** — Sequential instructions should be explicit, numbered, and given output structure per step—or better, chained as separate calls where each stage's output feeds the next. Models merge implied phases; they follow enumerated ones. Densifying the sentence worsens merging, and max_tokens/temperature do not create procedural ordering.

</details>

---

### Question 6 of 12

**Scenario:** Claude generates HTML pages for you. Responses consistently end with a helpful paragraph after the closing &lt;/html&gt; tag ("This page includes..."), which corrupts the files your pipeline writes to disk.

**Which API parameter cleanly removes the trailing commentary?**

- **A.** max_tokens — estimate the HTML length and cut generation at that count.
- **B.** top_k — restricting token choice prevents prose tokens from appearing after markup.
- **C.** temperature — commentary is a high-temperature artifact and disappears at 0.
- **D.** stop_sequences — add "&lt;/html&gt;" so generation halts at the closing tag (your code appends the tag back when saving).

<details>
<summary>Correct Answer</summary>

**D** — stop_sequences ends generation exactly when a specified string is emitted—the precise tool for "stop at the closing tag." A max_tokens guess truncates long pages or admits commentary on short ones; commentary is not a temperature artifact; top_k restricts the sampling distribution per token, not document structure.

</details>

---

### Question 7 of 12

**Scenario:** Your extraction schema has a `department` field typed as a free string. The model returns "Sales", "sales", "SALES", "Sales Dept.", and occasionally "Revenue Generation" for the same department, breaking downstream grouping.

**What schema change fixes this categorization drift?**

- **A.** Change the type to integer department codes the model should already know.
- **B.** Type the field as an enum of the canonical department values (plus an "other" escape with a detail field), so output is constrained to your controlled vocabulary.
- **C.** Add a "please be consistent" note in the field description while keeping free text.
- **D.** Post-process with a lowercase transform, which handles all observed variants.

<details>
<summary>Correct Answer</summary>

**B** — Enums constrain generation to a closed vocabulary—the schema-level fix for categorization drift—and the "other"+detail pattern keeps genuinely novel cases expressible without corrupting the taxonomy. Politeness notes are unenforced, lowercasing doesn't map "Revenue Generation" to "Sales", and magic integer codes the model must guess invite silent errors.

</details>

---

### Question 8 of 12

**Scenario:** After reading about chain-of-thought, an engineer adds "Before answering, reason extensively through every consideration in detail" to all prompts—including one that classifies emails as spam/not-spam at 40,000 requests per day. Classification accuracy was already 98%; latency has now tripled.

**What is the correct guidance?**

- **A.** Reasoning belongs only in system prompts, not user prompts; moving it fixes the latency.
- **B.** Keep it everywhere—reasoning can never hurt and the latency will amortize.
- **C.** Apply chain-of-thought selectively: it improves complex multi-step reasoning but adds cost and latency to simple tasks that gain nothing—the spam classifier should revert to direct answers.
- **D.** Chain-of-thought is deprecated; extended reasoning should never be prompted.

<details>
<summary>Correct Answer</summary>

**C** — CoT is a targeted tool: on tasks needing decomposition it lifts accuracy, but on high-volume trivial classification it burns tokens and time for no measurable gain (98% baseline leaves little headroom). Matching technique to task complexity is the core guidance. It is not deprecated, and message placement does not change its cost.

</details>

---

### Question 9 of 12

**Scenario:** You send Claude four contracts in one request and ask which one contains a change-of-control clause. Responses sometimes attribute the clause to the wrong contract.

**What prompt structure reduces cross-document confusion?**

- **A.** Alternate the contracts between user and assistant message roles for visual separation.
- **B.** Wrap each contract in an indexed &lt;document&gt; tag with metadata (source/title), e.g., &lt;document index="2"&gt;&lt;source&gt;acme_msa.pdf&lt;/source&gt;...&lt;/document&gt;, and ask Claude to cite the index and quote the clause when answering.
- **C.** Concatenate the contracts with blank lines and mention there are four of them.
- **D.** Ask the question four separate times, once per contract, and merge answers manually.

<details>
<summary>Correct Answer</summary>

**B** — Anthropic's multi-document guidance: give each document an explicitly tagged, indexed wrapper with metadata, and require index-cited, quote-grounded answers—making attribution structural rather than inferred. Blank-line concatenation is exactly what causes bleed; assistant-role turns misrepresent the conversation; four calls work but quadruple cost and lose cross-document comparison.

</details>

---

### Question 10 of 12

**Scenario:** Your research assistant summarizes scientific articles. Reviewers find the summaries occasionally include claims that appear nowhere in the source article—plausible-sounding additions from the model's background knowledge.

**Which prompting technique most directly grounds the output?**

- **A.** Ask for the summary in bullet points, which are harder to fabricate than prose.
- **B.** Add "do not hallucinate" to the system prompt.
- **C.** Reduce max_tokens so there is less room for invented material.
- **D.** Require the model to first extract verbatim supporting quotes for each claim into a quotes section, then write the summary using only content backed by those quotes, citing them.

<details>
<summary>Correct Answer</summary>

**D** — Quote-first grounding makes fidelity verifiable: extraction forces the model to locate actual source text, the summary is constrained to quote-backed claims, and reviewers can check citations mechanically. A bare "don't hallucinate" instruction lacks an enforcement structure, shorter outputs just mean shorter fabrications, and format has no effect on faithfulness.

</details>

---

### Question 11 of 12

**Scenario:** A prompt asks Claude to "grade this essay well." Graders complain scores are arbitrary: the same essay gets different grades across runs, and nobody can articulate what a 7/10 means.

**What is the fundamental fix?**

- **A.** Set temperature to 0, making the arbitrary grades at least reproducible.
- **B.** Fine-tune a model on graded essays, since prompting cannot express grading standards.
- **C.** Define an explicit rubric in the prompt—named criteria, level descriptors for each score, and required per-criterion justifications—so the model grades against stated standards instead of an unstated notion of "well."
- **D.** Average five runs so noise cancels out.

<details>
<summary>Correct Answer</summary>

**C** — Vague success criteria produce vague behavior: an explicit rubric with per-level descriptors turns grading into checkable classification, and required justifications expose the reasoning for audit. Temperature 0 makes undefined standards consistent-but-still-undefined, averaging polishes noise around an unspecified target, and prompting expresses rubrics perfectly well.

</details>

---

### Question 12 of 12

**Scenario:** One pipeline generates creative marketing taglines; another extracts monetary amounts from receipts. Both currently run with identical sampling settings, and a teammate asks how temperature should differ between them.

**What is the appropriate configuration?**

- **A.** Temperature has no effect on either task; it only changes response length.
- **B.** High temperature for extraction so the model can creatively infer missing amounts; low for taglines to keep brand language consistent.
- **C.** Lower temperature (near 0) for the deterministic extraction task where there is one right answer; higher temperature for tagline generation where varied, creative outputs are the goal.
- **D.** Temperature 0 for both—maximum determinism is always preferable in production.

<details>
<summary>Correct Answer</summary>

**C** — Temperature tunes output diversity: analytical/extraction tasks with a single correct answer want near-deterministic sampling, while creative generation benefits from exploration. Reversing this invites fabricated amounts and repetitive taglines; forcing 0 everywhere suppresses the diversity creative tasks exist to produce; and temperature affects token selection, not length.

</details>

---

## Domain 5: Context Management & Reliability

### Question 1 of 9

**Scenario:** You are enabling prompt caching for an assistant with: a large system prompt (static), 15 tool definitions (static), a per-user profile (changes per user), and the conversation (changes every turn). You must decide content ordering and breakpoint placement.

**What is the correct arrangement?**

- **A.** Order content stable-first—tools, then system prompt—with a cache breakpoint after the static prefix; per-user and per-turn content goes after the breakpoint so it never invalidates the cached prefix.
- **B.** Caching is automatic and order-independent, so no arrangement matters.
- **C.** Scatter cache breakpoints after every content block; more breakpoints always mean more savings.
- **D.** Place the user profile first since personalization is most important, with the breakpoint after it.

<details>
<summary>Correct Answer</summary>

**A** — Caching matches exact prefixes: stable content (tools, system prompt) must precede volatile content, with the breakpoint marking the end of the reusable prefix. A per-user block placed first makes every user a cache miss. Breakpoints are limited and only useful at stability boundaries, and while cache reads require exact prefix matches, arrangement is entirely yours to control—and decisive.

</details>

---

### Question 2 of 9

**Scenario:** Claude Code auto-compacts your session during a long refactor. Afterward, the assistant remembers your architectural decisions but has lost the precise list of the 14 files already migrated, and starts re-editing completed files.

**What practice prevents this class of loss?**

- **A.** Disable compaction entirely; sessions should simply end when context fills.
- **B.** Track fine-grained progress in an external artifact—e.g., a checklist file or TodoWrite-style list updated as work completes—so compaction can summarize conversation while durable state lives outside it.
- **C.** Ask Claude to memorize the file list "with high priority" before compaction runs.
- **D.** Re-run the full migration from scratch after each compaction to restore certainty.

<details>
<summary>Correct Answer</summary>

**B** — Compaction is lossy by design—summaries preserve gist, not inventories. Precise operational state (which files are done) belongs in durable external artifacts the agent re-reads, a core context-engineering pattern (structured note-taking). Disabling compaction trades loss for hard failure at the window limit; "memorize harder" is not a mechanism; re-running from scratch is what checkpointing exists to avoid.

</details>

---

### Question 3 of 9

**Scenario:** Your agent handles month-long customer engagements via the API. Each new conversation starts blank, and customers repeat their configuration details every session. You want the agent to accumulate durable knowledge per customer across conversations.

**Which API capability directly supports this?**

- **A.** Prompt caching — cached prefixes persist knowledge between sessions indefinitely.
- **B.** Raising max_tokens — longer responses let the model restate everything it knows.
- **C.** The Batches API — batches share a common memory pool across requests.
- **D.** The memory tool — Claude reads and writes persistent memory files (stored client-side) across conversations, checking memory before tasks and recording learnings as it works.

<details>
<summary>Correct Answer</summary>

**D** — The memory tool gives Claude file-based persistent storage under your application's control: it can consult and update memory files across sessions, exactly the cross-conversation accumulation described. Prompt caches are short-lived request optimizations, not knowledge stores; max_tokens affects one response's length; batch requests are independent, sharing nothing.

</details>

---

### Question 4 of 9

**Scenario:** Your team gains access to a 1M-token context window and proposes deleting the RAG layer: "just put the entire knowledge base in every request." The knowledge base is 700K tokens; queries typically need under 2K tokens of it.

**What is the correct assessment?**

- **A.** Correct, but only after enabling prompt caching, which makes the 700K tokens free.
- **B.** Incorrect, because knowledge bases may not legally be included in prompts.
- **C.** Correct proposal—if content fits the window, retrieval adds only complexity.
- **D.** A bigger window doesn't repeal context engineering: attention still degrades over huge low-relevance contexts, and paying 700K input tokens per query for 2K of relevance is enormous waste—targeted retrieval remains the right design.

<details>
<summary>Correct Answer</summary>

**D** — Long windows raise the ceiling, not the wisdom of filling it: models still attend better to small, high-signal contexts (context rot), latency grows with input size, and caching discounts—but does not eliminate—input costs (cache reads still bill, and any KB update invalidates). Retrieval keeps each request lean and relevant. There is no such legal prohibition.

</details>

---

### Question 5 of 9

**Scenario:** You submit a 20,000-request batch to the Message Batches API. Your engineer writes code that downloads results and assumes result N corresponds to input N by position.

**Why will this correlation logic fail?**

- **A.** Batches above 10,000 requests are rejected, so the code never runs.
- **B.** The API returns results as one merged document with no per-request boundaries.
- **C.** Batch results are not guaranteed to be returned in submission order—each request must carry a unique custom_id, and results must be matched by custom_id, not position.
- **D.** Results expire after five minutes, before any download completes.

<details>
<summary>Correct Answer</summary>

**C** — The Batches API processes requests concurrently and may return results in any order; the documented contract is correlation via the custom_id you set on each request. Positional assumptions silently mismatch inputs and outputs—dangerous precisely because it often *looks* right in small tests. The other constraints are invented.

</details>

---

### Question 6 of 9

**Scenario:** Your service generates 25,000-token analysis reports with a single non-streaming API call. Requests intermittently die with network timeouts after several minutes, losing the whole generation.

**What is the recommended change?**

- **A.** Split the request across two API keys so each holds the connection half as long.
- **B.** Use streaming — receive the response incrementally as server-sent events, avoiding long idle connections that hit network timeouts on large generations (and consider whether such long outputs should be chunked anyway).
- **C.** Retry the non-streaming call in a loop until one attempt survives the timeout window.
- **D.** Raise temperature so the model finishes faster.

<details>
<summary>Correct Answer</summary>

**B** — Long generations over idle-looking connections are exactly what streaming solves: tokens flow as produced, intermediaries see activity, and you render progress incrementally. Anthropic recommends (and for very long operations may require) streaming. Blind retries gamble repeatedly at full cost, temperature does not control generation speed, and API-key splitting is not a connection mechanism.

</details>

---

### Question 7 of 9

**Scenario:** A customer reports that one specific request produced a wildly wrong answer yesterday at 14:32. Your logs contain only your own application's request payloads. Anthropic support asks you for something you did not store.

**What should production API integrations always log for diagnosability?**

- **A.** Nothing—the API keeps full logs retrievable by timestamp alone.
- **B.** The customer's personal data in full, to reproduce the request exactly.
- **C.** The request id returned with each API response (and enough metadata to correlate it to your internal transaction), which uniquely identifies the exchange for debugging and support escalation.
- **D.** Only aggregate token counts, since individual requests cannot be investigated.

<details>
<summary>Correct Answer</summary>

**C** — Every API response carries a unique request id; logging it alongside your transaction metadata is the basic observability practice that makes a specific historical exchange identifiable for internal debugging and support investigation. Timestamp-only lookups are ambiguous at scale, aggregates cannot explain one bad answer, and logging maximal personal data is a compliance liability, not a diagnostic strategy.

</details>

---

### Question 8 of 9

**Scenario:** Your product depends on a single synchronous Claude call in the checkout flow. During a brief API disruption, the whole checkout page hung indefinitely and customers abandoned carts. Post-incident review asks for resilience improvements.

**Which design best balances reliability and user experience?**

- **A.** Show customers an error page instructing them to return when the API recovers.
- **B.** Triple the retry count with no timeout so requests eventually succeed.
- **C.** Remove the LLM feature from checkout permanently; third-party calls have no place in revenue paths.
- **D.** Add timeouts with bounded retries (exponential backoff), and a graceful degradation path—e.g., proceed with a cached/simpler non-LLM fallback and mark the enrichment for async completion—so checkout never blocks indefinitely on the API.

<details>
<summary>Correct Answer</summary>

**D** — Production reliability engineering: bound every external call with timeouts, retry transient failures with backoff, and design an explicit degraded mode so the critical path survives dependency outages. Unlimited retries with no timeout reproduce the hang; an outage-facing error page abandons revenue; and wholesale feature removal is a business decision masquerading as an engineering fix when graceful degradation suffices.

</details>

---

### Question 9 of 9

**Scenario:** You are designing evaluation for two systems: (1) a ticket-category classifier with a fixed label set, and (2) an assistant producing free-form incident postmortems. A teammate proposes using exact-match string comparison as the grader for both.

**How should the graders differ?**

- **A.** Neither system needs automated grading—manual review of every output is the only trustworthy method.
- **B.** LLM-as-judge for both, since programmatic grading is obsolete.
- **C.** Exact/programmatic matching suits the classifier's closed label set; the open-ended postmortems need rubric-based grading—LLM-as-judge against defined criteria, calibrated with periodic human review.
- **D.** Exact match works for both if you write enough reference postmortems to compare against.

<details>
<summary>Correct Answer</summary>

**C** — Grader choice follows output space: closed-set classification grades cheaply and perfectly with programmatic comparison, while free-form prose has unbounded valid phrasings—no reference set covers it—so rubric-driven LLM judging with human calibration is the workable approach. Code-gradable tasks should prefer code (cheaper, deterministic); full manual review does not scale and defeats continuous evaluation.

</details>

---

*Total: 60 questions · D1:16 D2:11 D3:12 D4:12 D5:9 (27/18/20/20/15%)*

