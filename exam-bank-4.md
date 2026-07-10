# Claude Certification Mock Exam — Question Bank 4 (CCA-F Style, 30 questions)

> Harder distractors modeled on real CCA-F question style: parallel option lengths, plausible-but-subtly-wrong alternatives, and options that answer a different question than the one asked. Read the question stem carefully — several distractors are reasonable actions that don't answer what was asked.

---

## Domain 1: Agentic Architecture & Orchestration

### Question 1 of 8

**Scenario:** Customer Support Resolution Agent — Your billing agent's loop never terminates for some tickets: after the final customer-facing answer, the orchestrator sends another API call, gets a short courtesy reply, and repeats until the iteration cap. The loop's exit condition checks whether the response contains a tool_use content block.

**What is the flaw in this loop design?**

- **A.** Courtesy replies indicate the temperature is too high; at temperature 0 the model would stop generating follow-ups.
- **B.** The orchestrator should check for an empty text block, which is the API's completion signal after tool use ends.
- **C.** The iteration cap is too low to allow natural completion, so the loop is cut off before Claude signals it is done.
- **D.** The loop uses content inspection instead of stop_reason; it should continue on stop_reason "tool_use" and terminate on "end_turn".

<details>
<summary>Correct Answer</summary>

**D** — Checking for the absence of tool_use blocks looks equivalent to checking stop_reason but is not: a response can lack tool_use yet the loop logic re-invokes anyway, and structured signals exist precisely so orchestrators don't infer intent from content. stop_reason "end_turn" is the API's explicit termination signal. The cap being reached is a symptom, not the flaw; temperature doesn't control turn completion; an empty text block is not an API completion signal.

</details>

---

### Question 2 of 8

**Scenario:** Multi-Agent Research System — Your coordinator must dispatch patent search, market analysis, and competitor review to three subagents. All three tasks are independent, and total latency matters.

**How should the coordinator dispatch them?**

- **A.** Emit all three Task tool calls in a single response so the framework executes them concurrently.
- **B.** Give each subagent its own MCP endpoint so the coordinator holds three concurrent connections.
- **C.** Add "parallel: true" to the coordinator's system prompt so dispatch happens before results are read.
- **D.** Stream the response and emit the Task calls one by one so each subagent starts as its block arrives.

<details>
<summary>Correct Answer</summary>

**A** — Parallel subagent execution comes from the coordinator emitting multiple Task tool calls in one response; the orchestration framework runs them concurrently and returns all results together. Streaming changes delivery of the same response, not execution semantics—the calls are already in one response or they aren't. There is no "parallel: true" prompt directive, and MCP connection topology is unrelated to how Task calls get scheduled.

</details>

---

### Question 3 of 8

**Scenario:** Multi-Agent Research System — Your summarizer subagent produces summaries referencing web-search findings it was never assigned to see. The team is debating how context could have crossed between subagents.

**What is the MOST likely cause?**

- **A.** The coordinator is including the web researcher's results in the prompt it sends when dispatching the summarizer.
- **B.** Subagents share a rolling memory by default, so each one reads the others' outputs unless isolation is configured.
- **C.** A prompt-cache hit on the shared prefix is replaying the web researcher's output into the summarizer's request.
- **D.** The subagents run on the same model, so knowledge acquired in one invocation carries into the next at decode time.

<details>
<summary>Correct Answer</summary>

**A** — Subagent contexts are isolated by design: they see exactly what the dispatching prompt contains, nothing more. So when information "leaks," the boring explanation is almost always correct—the coordinator put it there, often by templating its own conversation state into dispatch prompts. There is no default shared memory; prompt caching returns identical prefixes, it never injects other requests' outputs; and models do not retain state between invocations.

</details>

---

### Question 4 of 8

**Scenario:** Customer Support Resolution Agent — A financial-services agent hits a refund policy that genuinely supports two contradictory readings for the customer's case. The agent has already gathered all account and transaction data.

**What should the agent do?**

- **A.** Apply the company-favorable interpretation and note the ambiguity in the case log for later policy review.
- **B.** Apply the customer-favorable interpretation and proceed, since ambiguity should never cost the customer.
- **C.** Escalate to a human with the case context and the specific policy sections that conflict, since policy interpretation is not the agent's call.
- **D.** Ask the customer a few clarifying questions to determine which interpretation of the ambiguous policy best fits their situation.

<details>
<summary>Correct Answer</summary>

**C** — The ambiguity is in the policy, not the facts: the customer cannot resolve how the company interprets its own rules, so clarifying questions—usually the right move for factual ambiguity—are the trap here. Autonomously picking either interpretation (favorable or not) has the agent inventing policy, which carries financial and consistency consequences. Escalation with the conflicting sections attached is the designed use of human judgment.

</details>

---

### Question 5 of 8

**Scenario:** Customer Support Resolution Agent — Your team escalates tickets to humans whenever the agent detects customer frustration. A quarter later: human queues are full of simple tickets from annoyed customers, while calm customers received wrong answers on genuinely complex policy cases.

**What is the PRIMARY problem with sentiment-based escalation?**

- **A.** Sentiment thresholds are culturally miscalibrated, so reserved customers rarely trip the escalation rule.
- **B.** Detected frustration compounds: each escalation reinforces the signal and the system escalates earlier every turn.
- **C.** Sentiment detection requires an extra classification call per turn, doubling latency and per-ticket cost.
- **D.** Sentiment does not track case complexity, so it routes the wrong cases in both directions.

<details>
<summary>Correct Answer</summary>

**D** — Escalation exists to route work the agent can't do correctly—a function of case difficulty, not customer mood. The scenario shows both failure directions: frustrated-but-simple flows to humans, calm-but-complex stays with the agent. That mismatch is structural. Latency overhead and cultural calibration are real but secondary concerns, and the compounding-feedback claim describes a dynamic the scenario gives no evidence of.

</details>

---

### Question 6 of 8

**Scenario:** Developer Productivity with Claude — Your coding agent iterates on a bug fix: edit, run the test suite, read results, edit again. You need to define when the agent should consider the task complete.

**Which completion condition is most reliable?**

- **A.** The diff matches the fix plan the model produced before editing, confirming the plan was implemented.
- **B.** The model states the fix is complete and its self-assessed confidence exceeds a set threshold.
- **C.** The previously failing test passes and the rest of the suite still passes—verified by actually running it.
- **D.** Two consecutive iterations produce no further code changes, indicating the model has converged.

<details>
<summary>Correct Answer</summary>

**C** — When ground truth is executable, use it: a passing target test plus a green suite is objective evidence the fix works and broke nothing. Self-assessed completion and confidence are poorly calibrated; plan-conformance verifies the model did what it intended, not that its intention was correct; and convergence detects that the model stopped changing things—which is exactly what happens when it's stuck or wrongly satisfied.

</details>

---

### Question 7 of 8

**Scenario:** Multi-Agent Research System — Budget pressure forces you to downgrade the model tier of exactly one component: the coordinator (decomposes queries, dispatches, synthesizes) or one of the interchangeable search subagents (runs searches, summarizes results).

**Which downgrade is safer, and why?**

- **A.** Downgrade both to keep tiers uniform, since mixed-capability systems fail in harder-to-debug ways.
- **B.** Downgrade the coordinator: it mostly routes messages between subagents, while the subagents do the substantive intellectual work.
- **C.** Downgrade a search subagent: its errors are localized and recoverable, while coordinator errors in decomposition and synthesis contaminate the entire run.
- **D.** Downgrade neither and reduce the number of research runs instead, since tier mixing produces inconsistent report tone.

<details>
<summary>Correct Answer</summary>

**C** — The coordinator's outputs are structural: a flawed decomposition means the right research never happens, and flawed synthesis corrupts every finding at merge—failures with run-wide blast radius. A weaker search subagent produces a weaker slice of the research, which validation and other sources can compensate for. "The coordinator just routes" understates planning and synthesis, and neither uniform-tier argument reflects how these systems actually fail.

</details>

---

### Question 8 of 8

**Scenario:** Customer Support Resolution Agent — Your agent orchestrates multi-step resolutions (verify identity → check eligibility → process → confirm). The process crashes occasionally mid-workflow, and on restart the agent has no idea a resolution was half-completed—some customers got refunds processed twice.

**Where should workflow progress state live?**

- **A.** In durable orchestration-layer storage, checkpointed per completed step and consulted on restart.
- **B.** In a case-facts block maintained by the summarization pipeline so it survives context compaction.
- **C.** In the model's context window, as a running summary the agent updates after each completed step.
- **D.** In the system prompt, regenerated at each session start from the agent's accumulated memory of prior conversations with the customer.

<details>
<summary>Correct Answer</summary>

**A** — Context-based state dies with the process: surviving a crash requires durable external state owned by the orchestration layer, checked before any step re-executes (which is also what makes retried refunds safe). The context-window and case-facts options solve a different problem—information surviving *within* a live session across compaction—not state surviving process death. Regenerating a system prompt from "memory of prior conversations" assumes persistence that doesn't exist by default.

</details>

---

## Domain 2: Tool Design & MCP Integration

### Question 1 of 6

**Scenario:** Customer Support Resolution Agent — Company policy: refunds over $500 require manager approval, no exceptions. A developer implements this as a system prompt rule: "You MUST NEVER process refunds over $500 without manager approval," repeated at the end of the prompt in capitals.

**What is the correct assessment?**

- **A.** Sufficient: Claude reliably follows strongly worded system prompt rules, and repeating the rule near the end of the prompt maximizes adherence.
- **B.** Insufficient: financial rules need programmatic enforcement—the tool or orchestration layer should reject over-limit amounts and return an escalation path.
- **C.** Nearly sufficient: adding few-shot examples of correct refusals would close the remaining reliability gap in the prompt-only approach.
- **D.** Use both, with the programmatic check implemented as a logger that records over-limit refunds for daily compliance review.

<details>
<summary>Correct Answer</summary>

**B** — Prompt instructions are probabilistic under adversarial phrasing, conversation pressure, and edge cases; when a violation has direct financial consequences, the guarantee must be structural—a check the model cannot talk its way past. Few-shot examples raise compliance rates without making them 1.0, and a "check" demoted to passive logging catches violations after the money moved. Confidence in capitalized rules is precisely the misconception this policy cannot afford.

</details>

---

### Question 2 of 6

**Scenario:** Developer Productivity with Claude — Your team shares a GitHub MCP server and a project database tool. Every developer cloning the repo should get both, and the GitHub token must not be committed.

**Where does this configuration belong?**

- **A.** In the CI pipeline's runner image, so the tools are provisioned wherever claude -p executes automated jobs.
- **B.** In each developer's ~/.claude.json, with the exact JSON snippet documented on the team wiki for copy-paste.
- **C.** In the project's .mcp.json, version-controlled, with secrets referenced as environment variables like ${GITHUB_TOKEN}.
- **D.** In CLAUDE.md as a documented list of server URLs and startup commands that Claude reads and connects to at session start.

<details>
<summary>Correct Answer</summary>

**C** — Project-scoped .mcp.json is the mechanism designed for team-shared servers: committed to the repo, applied on clone, with environment-variable expansion keeping credentials out of git. Wiki-documented personal configs drift and don't onboard automatically; CLAUDE.md is instructions to the model, not a connection mechanism—Claude doesn't dial servers from prose; CI-image provisioning covers pipelines but leaves every developer's interactive sessions without the tools.

</details>

---

### Question 3 of 6

**Scenario:** Customer Support Resolution Agent — Your lookup_customer tool takes customer_id (the internal numeric ID), but transcripts show Claude regularly passes the customer's email address into it, causing lookup failures mid-conversation.

**What is the FIRST change to make?**

- **A.** Split the tool into lookup_by_id and lookup_by_email so each identifier type has a dedicated entry point.
- **B.** Tighten the parameter contract: a description stating the exact expected format with an example, plus a schema pattern rejecting non-conforming values.
- **C.** Add a wrapper that detects emails passed as IDs and silently resolves them to the numeric ID before lookup.
- **D.** Add few-shot examples to the system prompt demonstrating correct lookup_customer calls across the team's most common support conversations.

<details>
<summary>Correct Answer</summary>

**B** — Wrong-argument patterns usually trace to an underspecified parameter contract: a precise description ("internal numeric ID, e.g. 4471932 — not email") plus schema constraints fixes the model's understanding at the source and makes violations fail loudly. Silent coercion hides the mismatch and adds ambiguity when an email maps to multiple accounts. Few-shot patches over an unclear contract, and splitting tools may be a fine second step—but it's a redesign, not the first fix for a documentation defect.

</details>

---

### Question 4 of 6

**Scenario:** Multi-Agent Research System — Your MCP server holds a curated corpus of industry reports. The client application should be able to browse the corpus and attach selected reports to a session as context before the model starts working; the model itself doesn't decide what to fetch.

**How should the corpus be exposed?**

- **A.** As a tool returning the full corpus index, letting the model decide which reports to retrieve during its run.
- **B.** As an MCP tool named fetch_report, since anything a session consumes should flow through a tool call.
- **C.** As MCP resources, which are application-controlled and designed for the client to browse and attach as context.
- **D.** As MCP prompts, one per report, so users can select reports the way they select slash commands.

<details>
<summary>Correct Answer</summary>

**C** — The control question decides the primitive: here the *application* selects and attaches content before the model acts—that is the resources primitive (application-controlled context), browsable and attachable without model round-trips. Tools are model-controlled invocations, which the scenario explicitly rules out. Prompts are parameterized interaction templates, not content containers; wrapping documents in them misuses the primitive.

</details>

---

### Question 5 of 6

**Scenario:** Developer Productivity with Claude — Your codebase-search tool returns every match with 30 lines of surrounding context; typical responses run 20,000+ tokens, and agents lose track of their task after two searches. Agents genuinely need the detail—but only for the two or three matches that matter.

**What is the correct tool redesign?**

- **A.** Return a concise match list (path, line, one-line preview) by default, with a parameter or follow-up tool to expand full context for chosen matches.
- **B.** Keep responses unchanged and instruct agents in the system prompt to skim results and re-focus on their task afterward.
- **C.** Reduce the surrounding context to 5 lines per match across the board, cutting every response's size proportionally.
- **D.** Have the tool rank matches by relevance and return only the single most relevant match with full context.

<details>
<summary>Correct Answer</summary>

**A** — The pattern is progressive disclosure: cheap overview first, expensive detail on demand for the items the agent selects. It preserves full-detail access (which the agents need) while cutting the default cost by an order of magnitude. Uniform truncation degrades the detail everywhere including where it matters; single-match returns gamble on the ranker against an agent that often needs to compare candidates; and prompt-level "skim it" still pays every token to receive the noise.

</details>

---

### Question 6 of 6

**Scenario:** Structured Data Extraction — Every inbound document must be classified by exactly one call to your classify_document tool—never a prose answer, never a different tool. Your request also includes three other extraction tools.

**Which configuration guarantees this?**

- **A.** An assistant prefill beginning the tool_use block so the model completes the classification call.
- **B.** tool_choice {"type": "auto"} plus a system prompt instruction to always classify first.
- **C.** tool_choice {"type": "any"}, which forces a tool call on every request.
- **D.** tool_choice {"type": "tool", "name": "classify_document"}, which forces that specific tool.

<details>
<summary>Correct Answer</summary>

**D** — Only the named-tool form guarantees both properties: a tool call happens *and* it is classify_document. The "any" option is the tempting near-miss—it forces some tool call but permits the model to pick one of the other three. "auto" with instructions leaves prose responses possible, and prefilling partial tool_use JSON is not a supported way to force tool invocation on the Messages API.

</details>

---

## Domain 3: Claude Code Configuration & Workflows

### Question 1 of 6

**Scenario:** Code Generation with Claude Code — Your monorepo has a Python backend and React frontend with conflicting conventions. You want Claude Code to apply backend standards when editing backend/ files and frontend standards when editing frontend/ files.

**What is the BEST configuration?**

- **A.** A custom MCP server that serves the correct standards as a resource keyed off each file path Claude opens.
- **B.** An environment variable like CLAUDE_PROFILE selecting the backend or frontend rule set when the session starts.
- **C.** All standards in the root CLAUDE.md under clear section headers, relying on Claude to apply the section matching the file at hand.
- **D.** Separate CLAUDE.md files in backend/ and frontend/, each carrying that area's standards, loaded when Claude works in those directories.

<details>
<summary>Correct Answer</summary>

**D** — Claude Code loads CLAUDE.md files from subdirectories relevant to where it's working, so per-directory files scope conventions to their code area automatically—no session-wide flag, no reliance on the model picking the right section. Root-file sections load everything everywhere and depend on model discipline; a session-level profile variable breaks the moment one session touches both halves; and a bespoke MCP server re-implements shipped behavior.

</details>

---

### Question 2 of 6

**Scenario:** Code Generation with Claude Code — Team-wide coding standards must reach every developer's Claude Code sessions automatically on clone, and changes to the standards must go through code review.

**Where should these instructions live?**

- **A.** In the project's CLAUDE.md, committed to version control.
- **B.** In the project's README.md, which Claude Code loads automatically at session start.
- **C.** In each developer's ~/.claude/CLAUDE.md, kept identical by team convention.
- **D.** In environment variables exported by the CI/CD pipeline configuration.

<details>
<summary>Correct Answer</summary>

**A** — The project CLAUDE.md is the file Claude Code automatically loads as project memory, and committing it gives exactly the required properties: automatic distribution on clone and review-gated changes. README.md is *not* auto-loaded as instructions—a common misconception. User-level files reach one machine each and drift immediately, and CI environment variables never touch interactive developer sessions.

</details>

---

### Question 3 of 6

**Scenario:** Claude Code for Continuous Integration — Your pipeline stage must run a Claude Code review non-interactively and hand structured results to the next stage for parsing.

**Which invocation is correct?**

- **A.** claude -p "review this diff for security issues" --output-format json
- **B.** claude "review this diff for security issues" --json < /dev/null
- **C.** claude -p "review this diff for security issues" — output is JSON by default in print mode
- **D.** claude --headless --format=json "review this diff for security issues"

<details>
<summary>Correct Answer</summary>

**A** — Two independent requirements, two flags: -p (print mode) runs headlessly and exits; --output-format json emits machine-parseable output. The distractors each break one: --json is not a flag and stdin redirection doesn't create print mode; print mode outputs text by default, so omitting the format flag hands the next stage prose; --headless and --format=json are invented flag names.

</details>

---

### Question 4 of 6

**Scenario:** Code Generation with Claude Code — You want a reusable /fix-issue command taking an issue number (e.g., /fix-issue 4172), which fetches the issue, implements a fix, and references the issue in the commit. The prompt logic is a single parameterized template your whole team should share.

**How should this be implemented?**

- **A.** A skill in .claude/skills/, since skills are the mechanism for anything reusable across the team.
- **B.** A PreToolUse hook that intercepts messages starting with /fix-issue and rewrites them into the full prompt.
- **C.** A section in CLAUDE.md documenting the workflow, invoked by asking Claude to "run the fix-issue workflow".
- **D.** A markdown file in the repo's .claude/commands/ using $ARGUMENTS where the issue number is substituted.

<details>
<summary>Correct Answer</summary>

**D** — A single parameterized prompt template is precisely what custom slash commands are: a markdown file in .claude/commands/ (shared via the repo), with $ARGUMENTS interpolating what follows the command. Skills earn their overhead for multi-file capabilities with scripts and progressive disclosure—not a one-template prompt. CLAUDE.md prose isn't invocable with arguments, and hooks intercept tool events, not user message parsing.

</details>

---

### Question 5 of 6

**Scenario:** Claude Code for Continuous Integration — Security requires that your CI review agent can never execute git push or modify workflow files, even if a prompt injection in reviewed code instructs it to. The control must hold regardless of what the model decides.

**Which mechanism satisfies the requirement?**

- **A.** A Stop hook that audits the session transcript for forbidden commands when the agent finishes.
- **B.** A prominent CLAUDE.md rule forbidding pushes, since project memory loads into every CI session.
- **C.** A PreToolUse hook (or deny permission rules) that programmatically blocks matching commands before execution.
- **D.** A PostToolUse hook that detects push attempts and fails the pipeline run when one is found.

<details>
<summary>Correct Answer</summary>

**C** — "Regardless of what the model decides" specifies deterministic pre-execution enforcement: PreToolUse hooks and deny rules evaluate the tool call before it runs and can block it unconditionally. Both post-hoc options—PostToolUse detection and Stop-hook audits—fire after the push already happened, converting prevention into forensics. CLAUDE.md rules are instructions to the very model the requirement assumes may be compromised.

</details>

---

### Question 6 of 6

**Scenario:** Code Generation with Claude Code — Four tasks are queued for your afternoon with Claude Code. You'll use plan mode for exactly one of them.

**Which task MOST warrants plan mode?**

- **A.** Running the full test suite and producing a summary of which modules currently have failing tests.
- **B.** Migrating the authentication layer from session cookies to JWTs across the API surface, with open questions about token refresh and invalidation.
- **C.** Renaming a misspelled variable that appears in a single file and mechanically updating its two known call sites.
- **D.** Adding a docstring to one utility function following the project's documented docstring format and examples.

<details>
<summary>Correct Answer</summary>

**B** — Plan mode pays off where exploration must precede commitment: the auth migration is multi-file, architecturally consequential, and contains genuine design decisions (refresh flow, invalidation) that deserve read-only investigation and an approved plan before edits. The rename and docstring are small, well-specified, and trivially reversible—direct execution territory—and the test run is read-only reporting where plan mode adds pure ceremony.

</details>

---

## Domain 4: Prompt Engineering & Structured Output

### Question 1 of 6

**Scenario:** Structured Data Extraction — Your contract extractor's governing_law field is required in the schema. For contracts that never state a governing law, Claude fills the field by inferring a plausible jurisdiction from the parties' addresses.

**What change BEST addresses this?**

- **A.** Add "extract only information explicitly stated in the document" prominently at the top of the prompt.
- **B.** Add a post-processing check that flags governing_law values not found verbatim in the source text.
- **C.** Make governing_law nullable so the model can return null when the contract doesn't state it.
- **D.** Add few-shot examples of contracts with clearly stated governing-law clauses to anchor the pattern.

<details>
<summary>Correct Answer</summary>

**C** — A required field is a demand for a value: when the document has none, the schema itself forces the model to invent one, and no instruction fully overrides that pressure. Nullability removes the forcing function at the source. The explicit-only instruction fights the schema instead of fixing it; verbatim post-checks catch some fabrications after the fact (and false-positive on paraphrased jurisdictions); happy-path examples don't teach the absent case—they reinforce always-extracting.

</details>

---

### Question 2 of 6

**Scenario:** Claude Code for Continuous Integration — Generated API handlers must always include JSON-schema input validation. Claude Code produces correct handlers most of the time but omits the validation block in perhaps one handler out of six.

**What is the MOST effective way to make generation consistent?**

- **A.** Add few-shot examples of correctly validated handlers and a CLAUDE.md rule stating the validation requirement, so every generation is anchored to the pattern.
- **B.** Wrap all generated handlers in runtime validation middleware, so requests are validated whether or not the handler includes the block.
- **C.** Regenerate each handler up to three times and keep whichever version includes the validation block.
- **D.** Raise the generation temperature so the model explores handler variants until validation appears.

<details>
<summary>Correct Answer</summary>

**A** — The requirement is about what the generated code contains, and generation consistency is a prompting problem: concrete exemplars plus a persistent project rule anchor the pattern far more reliably than abstract instructions. The middleware option is the strong-sounding trap—it changes runtime behavior but leaves the generated handlers exactly as inconsistent as before, masking the defect the team wants fixed. Regeneration lotteries and temperature manipulation treat a systematic gap as random noise.

</details>

---

### Question 3 of 6

**Scenario:** Structured Data Extraction — Your pipeline intermittently receives malformed JSON—trailing commas, unquoted keys—breaking the deserializer. You want syntactic validity guaranteed by the platform, not achieved by asking nicely.

**Which approach provides the guarantee?**

- **A.** Structured outputs: supply your JSON schema in the request's output configuration so generation is constrained to schema-valid JSON.
- **B.** Temperature 0 combined with a system prompt stating "respond with valid JSON only, with no text before or after".
- **C.** A stop sequence of "}" so generation cannot continue past the end of the JSON object.
- **D.** A repair loop that feeds parse errors back to the model for correction, retrying up to three times.

<details>
<summary>Correct Answer</summary>

**A** — Structured outputs compile the schema into constraints on generation itself—validity is enforced by the platform, which is exactly what was asked. Determinism (temperature 0) makes output repeatable, not valid; instructions remain probabilistic. Repair loops usually converge but are the "achieved by retrying" pattern the requirement excludes, at extra latency and cost. A "}" stop sequence truncates at the first closing brace of any nested object, mangling valid output.

</details>

---

### Question 4 of 6

**Scenario:** Structured Data Extraction — Without structured outputs available on your account tier, you need Claude's response to start immediately with the opening brace of a JSON object—no preamble like "Here is the extracted data:".

**Which technique achieves this?**

- **A.** Prefill the assistant turn with "{" so generation continues the JSON directly.
- **B.** Add "do not include any preamble" as the final line of the system prompt.
- **C.** Lower max_tokens so there is no token budget available for a preamble.
- **D.** Set a stop sequence of "Here is" to prevent the standard preamble phrasing.

<details>
<summary>Correct Answer</summary>

**A** — Prefilling puts words in the assistant's mouth: the response must continue from the provided "{", making a preamble structurally impossible rather than merely discouraged. The instruction approach reduces but doesn't eliminate preambles. Stop sequences end generation when the sequence is *emitted*—a "Here is" stop sequence would truncate the response at the preamble instead of skipping it. max_tokens caps total length; the model would still spend its budget starting with prose.

</details>

---

### Question 5 of 6

**Scenario:** Structured Data Extraction — A teammate proposes adding a confidence field (0.0–1.0) to each extraction, auto-accepting anything above 0.9 and routing the rest to review. In a labeled trial, fields self-scored above 0.9 were wrong 11% of the time.

**What does the trial demonstrate?**

- **A.** The confidence field should be moved from the schema into the prompt so the model reasons about uncertainty before extracting.
- **B.** Self-reported confidence is poorly calibrated and cannot alone gate auto-acceptance; gates need validation against labeled data plus verifiable signals.
- **C.** The 0.9 threshold is simply too low for auto-acceptance and should be raised to 0.95 until the error rate falls to target.
- **D.** Confidence scoring works, since 89% accuracy on auto-accepted fields exceeds most human data-entry baselines.

<details>
<summary>Correct Answer</summary>

**B** — An 11% error rate inside the "high-confidence" bucket is the definition of miscalibration: the number the model reports does not mean what the pipeline treats it as meaning. Raising the threshold adjusts a dial on an unvalidated signal—the trial shows the signal itself is unreliable. Where the field lives doesn't change its calibration. And "89% is decent" misreads the design: auto-acceptance is reserved for cases believed near-certain, and 1-in-9 wrong is nowhere near that.

</details>

---

### Question 6 of 6

**Scenario:** Claude Code for Continuous Integration — Your reviewer surfaces 30+ findings per PR, most trivial (import ordering, variable-name taste). Developers now skim past everything, including the genuine bugs. You must fix the signal-to-noise ratio in the prompt.

**What is the BEST prompt change?**

- **A.** Sort findings by severity in descending order so the genuine bugs always appear at the top of every review the team reads.
- **B.** Define explicit criteria for what to report (correctness, security, data loss) and what to skip (linter-covered style, taste), with an example of each.
- **C.** Cap output at the five most severe findings per review so developers always see a short, manageable list per PR.
- **D.** Instruct the reviewer to be concise and to mention only the things that are truly important to the team's codebase.

<details>
<summary>Correct Answer</summary>

**B** — The model needs a definition of "reportable," not an appeal to importance: explicit inclusion/exclusion criteria with boundary examples change what gets flagged, delegating style policing to the linters that already do it deterministically. A hard cap of five arbitrarily truncates PRs with seven real bugs and still fills the list with nitpicks on clean PRs. "Truly important" is the vagueness that produced the noise. Sorting reorders the noise without reducing it.

</details>

---

## Domain 5: Context Management & Reliability

### Question 1 of 4

**Scenario:** Customer Support Resolution Agent — After an infrastructure change, your prompt-cache hit rate collapsed from 95% to near zero and input costs tripled. The system prompt and tool definitions are unchanged. Investigation shows a new load balancer assembles requests, and its serializer emits the tools array in nondeterministic order per request.

**Why did caching break?**

- **A.** Tool definitions are hashed separately from the system prompt, and the hash function is order-insensitive but version-dependent.
- **B.** The load balancer distributes requests across regions, and prompt caches are not shared between serving regions.
- **C.** The cache TTL expired during the migration window, and hit rates will recover gradually as entries repopulate over the day.
- **D.** Cache reads require an exact byte-for-byte prefix match; reordering tool definitions changes the prefix even though the tool set is identical.

<details>
<summary>Correct Answer</summary>

**D** — Prompt caching matches an exact prefix: tools, system prompt, then messages, byte for byte up to the breakpoint. Same tools in a different order is a different prefix—so every permutation is a cache miss. The fix is deterministic serialization. The regional-cache and hash-mechanics stories are invented plumbing, and TTL expiry would cause a brief dip that self-heals, not a persistent collapse tracking the load balancer's nondeterminism.

</details>

---

### Question 2 of 4

**Scenario:** Multi-Agent Research System — Your document-analysis agent runs 100+ tool calls per session; old tool results (bulk search output already digested into notes) fill the window and long runs die on context limits. Recent reasoning must stay verbatim.

**Which platform capability addresses this directly?**

- **A.** Streaming responses, so tool results are consumed incrementally instead of accumulating in the conversation.
- **B.** Context editing with tool-result clearing, which clears the oldest tool results past a threshold and inserts placeholders.
- **C.** Prompt caching over the tool results, so repeated results are stored once and referenced by cache key in later turns.
- **D.** The Batches API, which processes long-running agentic sessions without per-request context limits.

<details>
<summary>Correct Answer</summary>

**B** — Tool-result clearing is purpose-built for this: past a configured threshold, the oldest tool results are cleared (placeholders inserted so the model knows), preserving recent turns—exactly the stated constraint. The caching distractor misunderstands the mechanism: caching accelerates and discounts reprocessing of an identical prefix; the tokens still occupy the window. Streaming changes delivery timing, not context accumulation, and batch processing has the same context limits with added latency.

</details>

---

### Question 3 of 4

**Scenario:** Code Generation with Claude Code — During a long feature build, you're at 85% context capacity. You've just merged the completed data-layer work; next up is the unrelated UI layer. A teammate says to run /compact now; another says compaction loses information and you should never run it mid-project.

**What is the right call?**

- **A.** Compact now: a milestone boundary is the ideal compaction point, since in-flight details that summaries might lose are at their minimum.
- **B.** Avoid compaction and continue; Claude Code degrades gracefully as the window fills, which beats information loss.
- **C.** Compaction timing is irrelevant because the summary preserves all information regardless of when it runs.
- **D.** Compact only when capacity reaches 100%, extracting maximum value from the window before summarizing.

<details>
<summary>Correct Answer</summary>

**A** — Compaction is lossy, which is precisely why timing matters: at a task boundary, the state worth preserving is small and conclusion-shaped (what was decided, what's done), so the summary loses least. Waiting until the window is full forces compaction mid-task, when fragile in-flight detail is at its maximum—the worst moment. "Degrades gracefully" mislabels what saturation does to quality, and lossless summaries don't exist.

</details>

---

### Question 4 of 4

**Scenario:** Customer Support Resolution Agent — You've substantially rewritten your support agent's system prompt. Offline evals on historical tickets look better. The team debates rollout: ship to all traffic now, or canary it.

**What is the appropriate deployment practice?**

- **A.** Roll out to a small traffic slice, compare resolution and escalation metrics against the current prompt, and expand once the canary confirms the gains.
- **B.** Ship to all traffic immediately—offline evals on historical tickets already measured real-ticket performance.
- **C.** Run the new prompt in shadow mode indefinitely, since prompt changes that face customers should never carry any rollout risk.
- **D.** Ship to all traffic with a feature flag, relying on the ability to roll back quickly if aggregate metrics regress.

<details>
<summary>Correct Answer</summary>

**A** — Offline evals are necessary but not sufficient: historical tickets can't capture distribution shift, novel phrasings, or interaction effects with live tool latencies. A canary measures real impact with bounded blast radius. Full rollout on eval faith bets all customers on the gap between offline and online; indefinite shadow mode never collects the decision-driving evidence at bounded risk—it defers the decision forever; and flag-based rollback is damage control after full exposure, not risk containment before it.

</details>

---

*Total: 30 questions · D1:8 D2:6 D3:6 D4:6 D5:4 (~27/20/20/20/13%) · CCA-F style: parallel options, plausible distractors.*
