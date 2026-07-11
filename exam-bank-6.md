# Claude Certification Mock Exam — Question Bank 6 (Official Exam Guide Alignment)

> Every question maps to a task statement from the official CCA-F Exam Guide (v0.1). Out-of-scope topics (fine-tuning, streaming, rate limits, OAuth, caching internals, MCP hosting) are excluded. Six official scenarios, CCA-F question style.

---

## Domain 1: Agentic Architecture & Orchestration

### Question 1 of 16

**Scenario:** Customer Support Resolution Agent — [TS 1.1] Your agent calls lookup_order, and the tool executes successfully—but on the next API call, Claude asks the customer for the order details it just retrieved, as if the lookup never happened.

**What is the most likely implementation bug?**

- **A.** The model's context window was exceeded, silently dropping the oldest tool results first.
- **B.** The tool's response exceeded max_tokens, so the model received a truncated version it could not use.
- **C.** The tool executed after stop_reason was checked, so its result was attributed to the wrong turn.
- **D.** The orchestrator is not appending the tool_result to the conversation history sent in the next request.

<details>
<summary>Correct Answer</summary>

**D** — The agentic loop requires appending each tool result to the conversation before the next request; the model only knows what the message history contains, so an un-appended result simply never happened from Claude's perspective. max_tokens limits the model's output, not tool responses; one lookup does not overflow a context window; and stop_reason ordering does not reassign results across turns.

</details>

---

### Question 2 of 16

**Scenario:** Customer Support Resolution Agent — [TS 1.1] A code review of your agent's loop finds this termination logic: exit when the response text contains "resolved" or "anything else I can help with", or after 8 iterations, whichever comes first.

**What should the review require?**

- **A.** Keep phrase matching but make it case-insensitive and tolerant of punctuation variants.
- **B.** Lower the iteration cap to 5, making the fallback the primary termination path for predictability.
- **C.** Replace phrase matching with stop_reason checks: continue on "tool_use", terminate on "end_turn".
- **D.** Expand the phrase list, since two phrases cannot cover all the ways Claude signals completion.

<details>
<summary>Correct Answer</summary>

**C** — Parsing natural-language signals for loop termination is a named anti-pattern, as is using arbitrary iteration caps as the primary stopping mechanism. The API provides a structured signal: stop_reason "end_turn" means the model finished; "tool_use" means it needs tools executed. Both phrase-list expansions and matching robustness polish the anti-pattern instead of replacing it, and promoting the cap makes the wrong mechanism primary.

</details>

---

### Question 3 of 16

**Scenario:** Customer Support Resolution Agent — [TS 1.1] An engineer proposes replacing the agent's tool-selection reasoning with a hardcoded decision tree: if the message mentions "refund," call lookup_order then process_refund; if it mentions "account," call get_customer; and so on.

**Why does this fit poorly with the agent's stated purpose?**

- **A.** Keyword routing works but requires maintaining a synonym dictionary, which is operationally expensive.
- **B.** The agent handles high-ambiguity requests, where model-driven reasoning outperforms keyword branches on mixed phrasings.
- **C.** Decision trees are slower than model reasoning because each branch requires a separate API call.
- **D.** Hardcoded sequences are forbidden by the Agent SDK, which requires the model to choose every tool call.

<details>
<summary>Correct Answer</summary>

**B** — The distinction being tested: pre-configured decision trees suit predictable flows, while this agent exists precisely because requests are ambiguous—"I was charged after canceling my account" trips both keyword branches and needs contextual judgment. Decision trees are faster, not slower (no API call per branch); the SDK permits any orchestration style; and the maintenance objection understates the problem, which is capability, not cost.

</details>

---

### Question 4 of 16

**Scenario:** Multi-Agent Research System — [TS 1.2] Your coordinator dispatches search and analysis subagents, then invokes synthesis once and ships whatever it produces. Reports frequently have obvious gaps—subtopics with no findings—that nobody notices until readers complain.

**What orchestration pattern addresses this?**

- **A.** A disclaimer stage: append a limitations section listing subtopics the report may not have covered.
- **B.** An iterative refinement loop: evaluate synthesis for gaps, re-delegate targeted queries, re-invoke synthesis until sufficient.
- **C.** A larger initial dispatch: double the number of search subagents so first-pass coverage is rarely incomplete.
- **D.** A stronger synthesis model that can interpolate plausible findings for under-researched subtopics.

<details>
<summary>Correct Answer</summary>

**B** — Single-pass pipelines ship whatever the first attempt produced; the documented pattern is a refinement loop where the coordinator inspects synthesis output for gaps and re-delegates targeted research before re-synthesizing. Doubling initial fan-out spends more on guessing what gaps might occur instead of finding actual ones; disclaimers document failure rather than fix it; and interpolating findings without research is hallucination by design.

</details>

---

### Question 5 of 16

**Scenario:** Multi-Agent Research System — [TS 1.2] A teammate optimizes your hub-and-spoke system by letting the search subagent send results straight to the analysis subagent, bypassing the coordinator "to cut a hop."

**What does this optimization sacrifice?**

- **A.** Model quality, because subagent-to-subagent messages are processed at a lower priority tier.
- **B.** Observability, consistent error handling, and controlled information flow.
- **C.** Token efficiency, since direct transfers duplicate content that the coordinator would have deduplicated.
- **D.** Nothing significant; direct subagent links are the standard evolution of hub-and-spoke as systems mature.

<details>
<summary>Correct Answer</summary>

**B** — Hub-and-spoke routes everything through the coordinator deliberately: it is the single point where failures are caught and handled uniformly, flows are traced, and information is validated before propagating. A direct spoke-to-spoke link creates an invisible pathway where errors and bad data move unobserved. The pattern is not an immature phase of mesh communication, the token argument is invented, and no priority tiering exists for inter-agent messages.

</details>

---

### Question 6 of 16

**Scenario:** Multi-Agent Research System — [TS 1.2] Researching "the global impact of renewable energy," your system produces a well-cited report entirely about solar power—wind, hydro, geothermal, and policy dimensions are absent. Each subagent's individual output is high quality.

**Where is the defect?**

- **A.** In the search subagent's query strategy: it favored solar sources because they dominate search rankings.
- **B.** In the coordinator's task decomposition: it split the topic into solar-only subtasks.
- **C.** In the report generator: its template lacks required sections for each energy type.
- **D.** In the synthesis agent: it received diverse findings but organized the report around the strongest theme.

<details>
<summary>Correct Answer</summary>

**B** — When output quality is high but coverage is systematically narrow, the failure is upstream at decomposition: subagents research what they are assigned, and unassigned domains produce no findings for synthesis to include. Checking the coordinator's subtask list confirms it directly. Search-ranking bias would show up as weak wind/hydro findings rather than their total absence, and the synthesis and template explanations both presuppose the missing domains were assigned and researched—which the outcome contradicts.

</details>

---

### Question 7 of 16

**Scenario:** Multi-Agent Research System — [TS 1.3] Your coordinator agent's response includes a Task tool call to spawn the web-search subagent, but the call fails—the Task tool is not available to the coordinator.

**What configuration must be fixed?**

- **A.** The coordinator's allowedTools must include "Task"—subagent spawning requires it like any other tool permission.
- **B.** The .mcp.json must register a task-broker MCP server that transports Task calls between agents.
- **C.** The subagent's allowedTools must include "Task" so it can accept incoming task assignments.
- **D.** The coordinator's system prompt must declare the subagent roster so the Task tool activates.

<details>
<summary>Correct Answer</summary>

**A** — The Task tool is the spawning mechanism, and it is permissioned like any tool: a coordinator whose allowedTools omits "Task" cannot invoke subagents, period. The receiving subagent doesn't need Task to be spawned (only to spawn others); no MCP broker is involved—Task is an SDK-native tool; and system-prompt declarations describe behavior but never grant tool access.

</details>

---

### Question 8 of 16

**Scenario:** Multi-Agent Research System — [TS 1.3] Your document-analysis subagent occasionally rewrites source files it was given to analyze. Its AgentDefinition currently grants the same tool list as every other subagent: Read, Write, Edit, Bash, Grep, Glob, and your MCP document tools.

**What is the correct fix?**

- **A.** Restrict the analysis subagent's tools in its AgentDefinition to read-only operations.
- **B.** Add a system prompt line to the subagent: "You must never modify the documents you analyze."
- **C.** Route all analysis work through the coordinator, which is trusted with write access.
- **D.** Have the coordinator diff the documents after each analysis run and restore any that changed.

<details>
<summary>Correct Answer</summary>

**A** — AgentDefinition tool restrictions exist for exactly this: each subagent type should carry only the tools its role requires, making misuse structurally impossible rather than behaviorally discouraged. A prompt prohibition is probabilistic—the failure already observed; diff-and-restore is cleanup after corruption (and loses anything consumed downstream meanwhile); and centralizing analysis in the coordinator abandons delegation to avoid configuring it correctly.

</details>

---

### Question 9 of 16

**Scenario:** Multi-Agent Research System — [TS 1.3] Your coordinator passes findings to the synthesis subagent as one concatenated prose blob. Synthesis output cites claims but attributes them to the wrong sources, and page numbers vanish entirely.

**How should the handoff be structured?**

- **A.** As structured data: each finding carries its claim, evidence excerpt, source, and page number as distinct fields.
- **B.** As multiple messages: send one finding per user turn so the model processes them separately.
- **C.** As a footnoted essay: keep prose but add numbered footnotes the synthesis agent should preserve.
- **D.** As a shorter blob: summarize the findings harder so there is less text in which attribution can get lost.

<details>
<summary>Correct Answer</summary>

**A** — Attribution survives handoffs when it travels as structure: explicit claim/evidence/source/location fields give the synthesis agent unambiguous mappings to preserve, which is the documented practice for passing context between agents. Harder summarization destroys more metadata, not less; message-splitting changes packaging, not the prose-parsing problem; and footnoted prose still relies on the model to maintain fragile positional references.

</details>

---

### Question 10 of 16

**Scenario:** Customer Support Resolution Agent — [TS 1.4] A customer writes: "I was double-charged for order #881, my replacement from order #772 never shipped, and I want to update my card." The agent resolves the double-charge thoroughly, then ends the conversation.

**What workflow structure prevents dropped concerns?**

- **A.** Instruct the agent to always end conversations by asking whether anything else remains unresolved.
- **B.** Process one concern per conversation and tell customers to submit separate tickets for the others.
- **C.** Raise max_tokens so the agent has enough output budget to address all three concerns fully.
- **D.** Decompose into distinct concerns, investigate each with shared customer context, then synthesize one unified resolution.

<details>
<summary>Correct Answer</summary>

**D** — Multi-concern requests need explicit decomposition: enumerate the items, investigate each using shared context (one get_customer call serves all three), then synthesize a single response. That is the documented pattern. The closing question outsources completeness tracking to the customer after the failure; ticket-splitting converts one contact into three, destroying first-contact resolution; and output budget is not why the agent stopped after one concern.

</details>

---

### Question 11 of 16

**Scenario:** Customer Support Resolution Agent — [TS 1.4] Your agent escalates a billing dispute to a human team that works in a separate tool with no access to the chat transcript. Today's escalation payload is one line: "Customer upset about billing, please assist."

**What must the handoff contain instead?**

- **A.** The customer's sentiment trajectory across the conversation, so the human can calibrate their tone.
- **B.** The full raw transcript, since any summary risks omitting a detail the human might need.
- **C.** A structured summary: customer ID, root cause so far, disputed amount, actions taken, recommended next action.
- **D.** A link to the agent's session so the human can replay the conversation from inside the agent platform.

<details>
<summary>Correct Answer</summary>

**C** — Structured handoff summaries (customer ID, root cause, amount, recommended action) are the documented pattern when receiving agents lack transcript access: the human starts with the case's operative facts instead of reconstructing them. Raw transcripts bury those facts in dialogue the human must re-mine—and the premise says their tool can't access it anyway, which also rules out the session link. Sentiment trajectory is garnish, not case state.

</details>

---

### Question 12 of 16

**Scenario:** Customer Support Resolution Agent — [TS 1.5] Your agent consumes three MCP tools that return dates differently: get_customer uses Unix timestamps, lookup_order uses ISO 8601, and the shipping tool returns "MM/DD/YYYY" strings. The agent intermittently compares them wrong.

**What is the recommended normalization approach?**

- **A.** A normalize_dates tool the agent is instructed to call after any tool that returns dates.
- **B.** Few-shot examples showing correct cross-format date comparisons for the common cases.
- **C.** A PostToolUse hook that converts all date formats to one canonical form before the model ever sees the results.
- **D.** A system prompt section documenting each tool's date format so the model converts them itself.

<details>
<summary>Correct Answer</summary>

**C** — PostToolUse hooks intercept tool results for transformation before the model processes them—the documented pattern for normalizing heterogeneous formats deterministically in code. Prompt documentation and few-shot examples make the model do repeated, probabilistic conversion work; an extra normalize tool depends on the agent remembering to call it every time—the compliance problem in a new costume.

</details>

---

### Question 13 of 16

**Scenario:** Customer Support Resolution Agent — [TS 1.5] Policy: refunds over $500 require human approval. You implement a hook that intercepts process_refund calls. A call arrives for $742.

**What should the hook do?**

- **A.** Block the call silently; the agent will infer from the missing result that escalation is required.
- **B.** Block the call and return a message directing the agent to the escalation workflow.
- **C.** Allow the call but write a compliance log entry for the review team to audit within 24 hours.
- **D.** Reduce the amount to $500 and let the call proceed, satisfying policy while serving the customer.

<details>
<summary>Correct Answer</summary>

**B** — Interception hooks should block the violating action *and* redirect: returning an explanation gives the model what it needs to route to escalate_to_human and set customer expectations—block-and-guide, not just block. Silent blocking leaves the agent confused mid-conversation with no recoverable signal; rewriting the amount executes a transaction nobody requested; and log-and-allow is the absence of enforcement wearing its uniform.

</details>

---

### Question 14 of 16

**Scenario:** Developer Productivity with Claude — [TS 1.6] You are designing two workflows: (1) a PR review that always checks style, security, and test coverage; (2) "add comprehensive tests to this legacy codebase," where what needs testing emerges as the code is explored.

**Which decomposition strategy fits each?**

- **A.** Prompt chaining for both; testing work should follow the same three fixed passes as review work.
- **B.** Dynamic decomposition for both; fixed pipelines are legacy patterns that adaptive agents have superseded.
- **C.** Prompt chaining with fixed passes for the review; dynamic adaptive decomposition for the legacy-testing task.
- **D.** Dynamic decomposition for the review and prompt chaining for the testing task, since tests are more predictable than reviews.

<details>
<summary>Correct Answer</summary>

**C** — The selection rule: fixed, known aspects → prompt chaining (each pass focused, results predictable); open-ended discovery → adaptive decomposition (map structure, find high-impact areas, plan subtasks that adjust as dependencies emerge). The review's checklist is stable; the legacy task's subtasks cannot be known upfront. Neither pattern supersedes the other, and the reversed assignment mismatches both workloads.

</details>

---

### Question 15 of 16

**Scenario:** Developer Productivity with Claude — [TS 1.7] After a long session analyzing your payment module, you want to compare two refactoring strategies—strangler-fig versus in-place rewrite—each explored independently but building on the same completed analysis.

**What is the right session mechanism?**

- **A.** Explore strategy one, run /clear, then explore strategy two from a clean slate.
- **B.** Fork the session into two independent branches from the shared analysis baseline, exploring one strategy in each.
- **C.** Start two brand-new sessions and paste the analysis conclusions into each as an opening message.
- **D.** Explore both strategies alternately within the same session, labeling messages so the contexts stay separate.

<details>
<summary>Correct Answer</summary>

**B** — fork_session exists for exactly this: independent branches that each inherit the full shared baseline, so both explorations start from identical, complete context without cross-contamination. Interleaving in one session guarantees the strategies bleed into each other; pasted summaries are a lossy copy of an analysis the fork preserves in full; and /clear destroys the baseline the second exploration needs.

</details>

---

### Question 16 of 16

**Scenario:** Developer Productivity with Claude — [TS 1.7] You resume yesterday's named session about the checkout module—but overnight, a teammate merged changes to three of the files the session had analyzed. You are deciding how to proceed.

**What is the correct practice?**

- **A.** Resume and ask the model whether it remembers anything inaccurate about the codebase.
- **B.** Resume and continue normally; the session re-reads files automatically whenever it references them.
- **C.** Tell the resumed session which files changed so it re-analyzes those specifically.
- **D.** Never resume after any upstream change; stale sessions must always be discarded entirely.

<details>
<summary>Correct Answer</summary>

**C** — Resumed sessions carry tool results from *then*; the practice is to inform the agent of specific changes for targeted re-analysis when most context is still valid, or start fresh with an injected summary when prior results are broadly stale. Sessions do not automatically re-read previously analyzed files; discarding everything over three files wastes valid context; and the model cannot know its knowledge is stale—staleness lives in the world, not in its context.

</details>

---

## Domain 2: Tool Design & MCP Integration

### Question 1 of 11

**Scenario:** Customer Support Resolution Agent — [TS 2.1] You are rewriting the one-line description of lookup_order ("Retrieves order details") after repeated tool-selection failures.

**Which elements should the new description include?**

- **A.** The backend service name, database table, and index used, so the model understands the data source.
- **B.** Accepted input formats, example queries it handles, edge cases and boundaries, and when to use it versus get_customer.
- **C.** As little as possible—verbose descriptions consume tokens, and models infer purpose from tool names.
- **D.** A persuasive summary of the tool's speed and reliability to increase its selection probability.

<details>
<summary>Correct Answer</summary>

**B** — Descriptions are the model's primary selection input, and the guide is specific about what they need: input formats, example queries, edge cases, and boundary explanations distinguishing the tool from similar alternatives. Implementation internals don't help selection; persuasion biases rather than informs; and minimalism is the documented cause of unreliable selection among similar tools, not a virtue.

</details>

---

### Question 2 of 11

**Scenario:** Customer Support Resolution Agent — [TS 2.1] Both tools now have excellent descriptions, yet the agent still calls get_customer for order questions whenever the customer's message contains the word "my account". The pattern is precise and reproducible.

**What should you inspect?**

- **A.** The conversation history length, since long contexts bias selection toward earlier-defined tools.
- **B.** The system prompt, for keyword-sensitive instructions steering "account" messages toward customer tools.
- **C.** The model version, since selection regressions of this shape typically follow model updates.
- **D.** The tool schemas, since parameter names can override description semantics at selection time.

<details>
<summary>Correct Answer</summary>

**B** — A precise keyword-triggered pattern despite good descriptions points at the other selection input: system prompt wording. Instructions like "for account matters, use customer tools" create unintended associations that override well-written descriptions—the documented diagnostic is reviewing the prompt for keyword-sensitive steering. Parameter names don't override descriptions, and neither model updates nor context length produce this word-specific determinism.

</details>

---

### Question 3 of 11

**Scenario:** Multi-Agent Research System — [TS 2.1] Your analyze_document tool does everything: extracts data points, summarizes, and verifies claims against sources. Agents invoke it with vague expectations and get unpredictable output shapes back.

**What is the recommended redesign?**

- **A.** Split it into purpose-specific tools—extract_data_points, summarize_content, verify_claim_against_source.
- **B.** Add a mode parameter (extract | summarize | verify) so one tool serves all three intents explicitly.
- **C.** Let the output shape vary and have downstream agents branch on whichever shape arrives.
- **D.** Keep one tool but write a longer description enumerating everything it can return.

<details>
<summary>Correct Answer</summary>

**A** — Splitting generic tools into purpose-specific ones with defined contracts is the documented pattern: each tool's name declares intent, its output shape is predictable, and selection accuracy improves because the options are distinct. A mode parameter is defensible but keeps one name for three intents and one description doing triple duty—weaker selection signal, still-variable outputs. Longer descriptions of variable behavior document the problem; shape-branching downstream institutionalizes it.

</details>

---

### Question 4 of 11

**Scenario:** Customer Support Resolution Agent — [TS 2.2] process_refund can fail four ways: the payment service times out, the amount exceeds the order total, the order is outside the refund window, and the agent lacks permission for the account type. All four currently return isError with the text "Refund failed."

**What should error responses include?**

- **A.** Structured metadata: an errorCategory, an isRetryable flag, and a human-readable description per failure.
- **B.** The backend exception class and stack trace, giving the agent maximal diagnostic information.
- **C.** A numeric error code the agent can look up in a table provided in the system prompt.
- **D.** Nothing more—the isError flag already tells the agent the call failed, which is what matters.

<details>
<summary>Correct Answer</summary>

**A** — Uniform "Operation failed" responses prevent appropriate recovery: a timeout warrants retry, an over-amount error warrants correction, a window violation warrants customer explanation, and a permission error warrants escalation—four different behaviors requiring the agent to know which occurred. Structured errorCategory/isRetryable metadata is the documented pattern. Stack traces are noise the model can't act on; code-table lookups make comprehension indirect; the bare flag is exactly the uniformity that's failing.

</details>

---

### Question 5 of 11

**Scenario:** Multi-Agent Research System — [TS 2.2] Your web-search subagent hits a transient network blip on one query. It immediately propagates a failure event to the coordinator, which halts the search phase and re-plans, though a simple retry would have succeeded.

**What error-handling division is correct?**

- **A.** Subagents recover locally from transient failures (retry, adjust) and propagate only unresolvable errors—with partial results and what was attempted.
- **B.** Errors halt the whole run: research built on any failed operation is untrustworthy.
- **C.** All errors propagate immediately: the coordinator has the global view, so every decision belongs to it.
- **D.** Subagents suppress all errors and return whatever partial results exist, keeping the coordinator focused on synthesis.

<details>
<summary>Correct Answer</summary>

**A** — The documented division: local recovery for what the subagent can fix (a transient blip needs a retry, not a re-plan), escalation with context—partial results, attempts made—for what it cannot. Propagating everything floods the coordinator with noise and adds latency to trivially recoverable events; suppressing everything hides real failures inside plausible-looking results; and halting on any error makes the system's reliability the product of its flakiest dependency.

</details>

---

### Question 6 of 11

**Scenario:** Multi-Agent Research System — [TS 2.2] Your document-search tool returns isError: true with message "search failed" both when the index is unreachable and when a query legitimately matches zero documents. The coordinator retries both cases three times.

**Why must these two cases be separated?**

- **A.** The unreachable index should return empty results too, making the two cases consistent.
- **B.** Retrying zero-match queries is harmless but wasteful; the separation is purely a cost optimization.
- **C.** Zero matches is a successful result that ends the search line; only the unreachable index warrants retries.
- **D.** Both should retry, but zero-match cases should retry with the identical query in case the index updated.

<details>
<summary>Correct Answer</summary>

**C** — The guide draws this exact line: access failures need retry/recovery decisions; valid empty results represent successful queries with no matches and should be consumed as answers ("this topic has no coverage in the corpus"). Conflating them isn't just wasteful—an agent that treats "no documents exist" as a transient error never learns the true answer, and one that treats an outage as "no documents" reports false conclusions. Making both empty universalizes the worse failure.

</details>

---

### Question 7 of 11

**Scenario:** Multi-Agent Research System — [TS 2.3] Your synthesis subagent, provisioned with the full 18-tool platform toolset, occasionally fires off its own web searches mid-synthesis, producing unvetted findings that bypass the search subagent's quality controls.

**What is the correct tool distribution?**

- **A.** Remove all tools from the synthesis agent, since synthesis is a pure text-transformation task.
- **B.** Scope subagents to their roles' tools, giving synthesis one scoped verify_fact tool for its frequent need.
- **C.** Keep the full toolset but add "do not perform web searches" to the synthesis agent's system prompt.
- **D.** Give every subagent every tool, but log cross-role tool usage for weekly review.

<details>
<summary>Correct Answer</summary>

**B** — Two documented principles converge: broad toolsets degrade selection reliability, and agents misuse tools outside their specialization. Role-scoped access with a narrow cross-role tool for the high-frequency need (verify_fact) preserves capability without the bypass. Prompt prohibitions are the probabilistic version of the fix; stripping synthesis of all tools ignores its legitimate verification need; log-and-review observes the problem on a weekly delay instead of preventing it.

</details>

---

### Question 8 of 11

**Scenario:** Multi-Agent Research System — [TS 2.3] Your analysis subagent has a generic fetch_url tool. Twice this month it fetched arbitrary web URLs found inside analyzed documents, pulling irrelevant—and once, inappropriate—content into research reports.

**What is the recommended replacement?**

- **A.** The same fetch_url tool with a description warning against fetching URLs found inside documents.
- **B.** A PostToolUse hook that scans fetched content and deletes anything scored as irrelevant.
- **C.** A constrained load_document tool that validates requests against permitted document sources instead of fetching arbitrary URLs.
- **D.** A blocklist of known-bad domains checked before each fetch proceeds.

<details>
<summary>Correct Answer</summary>

**C** — Replacing generic tools with constrained alternatives is the documented pattern: load_document validating against permitted sources makes out-of-scope fetches impossible at the interface, matching the tool's capability to the agent's actual need. Description warnings are advisory; blocklists enumerate the infinite set of bad destinations instead of the finite set of good ones; and post-fetch content-scoring pays for the fetch, then applies a judgment call to undo it.

</details>

---

### Question 9 of 11

**Scenario:** Developer Productivity with Claude — [TS 2.4] Your team needs Jira integration for the productivity agent. An engineer has started building a custom MCP server wrapping Jira's REST API—estimated at three weeks of work.

**What should you check first?**

- **A.** Nothing—first-party control over integrations outweighs the availability of community options.
- **B.** Whether three weeks is realistic, since custom MCP servers typically take longer to harden.
- **C.** Whether Jira's API supports the custom server's authentication approach, since that drives the timeline.
- **D.** Whether an existing community MCP server for Jira already meets the need before building custom.

<details>
<summary>Correct Answer</summary>

**D** — The documented guidance: prefer existing community MCP servers for standard integrations (Jira is the guide's own example), reserving custom builds for genuinely team-specific workflows. Three weeks of engineering to re-wrap a standard API is the cost this guidance exists to prevent. The other options accept the custom build as a premise and audit its details—the estimate, the auth plan, the control philosophy—when the decision upstream of all of them hasn't been made.

</details>

---

### Question 10 of 11

**Scenario:** Developer Productivity with Claude — [TS 2.4] Your agent burns its first dozen tool calls each session exploring what exists: listing database schemas, enumerating documentation pages, and discovering issue-tracker projects before starting real work.

**What MCP capability reduces this exploratory overhead?**

- **A.** A discover_everything tool that runs all the enumeration calls in one batch at session start.
- **B.** A cron job that runs the exploration nightly and emails the results to the team.
- **C.** Expose the catalogs—schemas, doc hierarchies, project lists—as MCP resources.
- **D.** Instructions telling the agent to skip exploration and assume the environment matches its training data.

<details>
<summary>Correct Answer</summary>

**C** — MCP resources exist for exactly this: exposing content catalogs (issue summaries, documentation hierarchies, database schemas) so agents see what's available without spending tool calls discovering it. A batched enumeration tool still burns the calls and the tokens—one invoice instead of twelve; nightly emails inform humans, not the agent's context; and assuming the environment resembles training data is a hallucination directive.

</details>

---

### Question 11 of 11

**Scenario:** Developer Productivity with Claude — [TS 2.5] Your agent tries to Edit a config value, but the Edit fails: the target line `timeout: 30` appears eleven times in the file, so the match is not unique. The agent has already retried the identical Edit twice.

**What is the documented fallback?**

- **A.** Run Bash with sed to replace the eleventh occurrence by line offset arithmetic.
- **B.** Read the full file, then Write it back with the modification applied—reliable when unique anchor text cannot be found.
- **C.** Split the file into eleven fragments so each occurrence becomes unique, then Edit fragment eleven.
- **D.** Delete all eleven occurrences and re-add the correct one at the end of the file.

<details>
<summary>Correct Answer</summary>

**B** — The guide names this exact fallback: when Edit fails on non-unique text matches, use Read followed by Write for reliable modification—the agent sees the whole file and rewrites it with the one intended change. (Expanding the anchor to include surrounding unique context is also legitimate, but among these options Read+Write is the documented path.) Offset-arithmetic sed is fragile and unreviewable; mass-delete-and-append changes file semantics; and fragmenting a config file to satisfy a text matcher is destruction in service of the tool.

</details>

---

## Domain 3: Claude Code Configuration & Workflows

### Question 1 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.1] Your monorepo has six packages, each with its own standards document maintained by that package's owners. You want each package's CLAUDE.md to stay tiny while pulling in exactly the standards files relevant to it.

**Which mechanism supports this?**

- **A.** The @import syntax: each package's CLAUDE.md references the external standards files it needs.
- **B.** Symbolic links from each package directory to the standards files, which CLAUDE.md follows implicitly.
- **C.** A build step that concatenates standards into each CLAUDE.md before every commit.
- **D.** Environment variables listing standards paths, read by Claude Code at session start.

<details>
<summary>Correct Answer</summary>

**A** — @import exists for modular memory: a CLAUDE.md can reference external files, letting maintainers keep one source of truth per standards document while each package imports only what applies. Symlink-following is not a memory mechanism; a concatenating build step recreates the monolith on every commit and drifts between builds; and no environment-variable loading path exists for memory files.

</details>

---

### Question 2 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.1] Claude Code behaves differently on your machine than on a teammate's for identical prompts in the same repository. You suspect different instruction files are in play but aren't sure what's actually loaded.

**What is the direct way to diagnose this?**

- **A.** Run the /memory command in each session to see exactly which memory files are loaded, then compare.
- **B.** Diff the two machines' home directories for any file containing the word "claude".
- **C.** Delete ~/.claude on both machines and re-clone the repository to force identical states.
- **D.** Ask Claude in each session to summarize the instructions it believes it has received.

<details>
<summary>Correct Answer</summary>

**A** — /memory shows which memory files a session actually loaded—the designed diagnostic for exactly this "works differently on my machine" situation, immediately revealing a user-level file one machine has and the other lacks. Deleting configuration destroys the evidence while fixing nothing durably; home-directory diffing is a blunt search for what one command lists precisely; and the model's summary of its instructions is an unreliable paraphrase of what you need to see verbatim.

</details>

---

### Question 3 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.2] Your team's /deploy-preview skill requires an environment name, but developers keep invoking it bare, causing runs against a default environment nobody intended.

**Which frontmatter option addresses this?**

- **A.** argument-hint, which prompts developers for the required parameter when the skill is invoked without arguments.
- **B.** paths, which scopes the skill to environments matching its glob patterns.
- **C.** allowed-tools, which blocks execution when required arguments are absent.
- **D.** context: fork, which isolates the invocation until the missing argument is supplied.

<details>
<summary>Correct Answer</summary>

**A** — argument-hint is the frontmatter field for exactly this: it surfaces what parameters the skill expects, prompting the developer when they invoke it without arguments. The distractors are real configuration options with different jobs: context: fork isolates execution context, allowed-tools restricts tool access during the skill, and paths frontmatter belongs to rules files for conditional loading—none of them handle missing arguments.

</details>

---

### Question 4 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.2] Your /cleanup-imports skill only ever needs to read files and apply small edits. During one run, the model—confused by an unusual repo layout—executed a destructive git command mid-skill.

**How do you prevent this class of incident?**

- **A.** Configure allowed-tools in the skill's frontmatter to permit only the read and edit operations the skill needs.
- **B.** Rename the skill to /cleanup-imports-safe so the model treats it more cautiously.
- **C.** Add "never run git commands" to the skill's markdown body as its first instruction.
- **D.** Require developers to review each tool call during skill execution manually.

<details>
<summary>Correct Answer</summary>

**A** — Skills support allowed-tools frontmatter precisely to bound their capability: a skill restricted to read and edit operations cannot execute a git command no matter how confused the model gets—structural prevention, per the least-privilege pattern the guide applies to skill configuration. Body-text prohibitions are probabilistic; names carry no safety semantics; and full manual review sacrifices the automation the skill exists to provide.

</details>

---

### Question 5 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.4] Mid-feature, you need to understand how notifications flow through eight unfamiliar modules before designing your change. A teammate warns that letting this discovery happen in your main session will flood it with file dumps and search output.

**What is the recommended approach?**

- **A.** Use the Explore subagent for the discovery phase; it isolates the verbose output and returns a summary to your main conversation.
- **B.** Read the eight modules yourself and paste only your conclusions into the session.
- **C.** Do the discovery in the main session but run /compact after each module to keep the window lean.
- **D.** Skip discovery and design from the module names; the implementation will reveal the flow.

<details>
<summary>Correct Answer</summary>

**A** — The Explore subagent exists for verbose discovery: it runs the searches and reads in an isolated context and returns condensed findings, preserving your main session's window for design and implementation. Repeated /compact during discovery is lossy damage control mid-pollution; manual exploration abandons the tool that's good at tracing flows; and designing from names on eight unfamiliar modules is the costly-rework scenario plan-and-explore workflows exist to prevent.

</details>

---

### Question 6 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.4] Four tasks are queued. Three clearly need plan mode. Which one is appropriate for DIRECT execution?

**Which task suits direct execution?**

- **A.** Choosing between three integration approaches for a new payments provider, each with different infrastructure needs.
- **B.** Migrating the ORM library across 45+ files with two viable target libraries under consideration.
- **C.** Fixing a single-file null-pointer bug with a clear stack trace pointing at the exact function.
- **D.** Restructuring the monolith's module boundaries ahead of a microservices split.

<details>
<summary>Correct Answer</summary>

**C** — A single-file bug fix with a clear stack trace is the guide's own example of direct-execution territory: scope is known, the approach is unambiguous, and reversal is trivial. The other three carry plan mode's signature traits—large-scale multi-file change, architectural decisions, and multiple valid approaches whose trade-offs deserve exploration before any edit is made.

</details>

---

### Question 7 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.5] You ask Claude Code to build a caching layer for a domain you know poorly. You suspect there are design considerations—invalidation, failure modes—you haven't thought to specify.

**Which technique surfaces the unknown considerations before implementation?**

- **A.** Post-hoc review: implement first, then ask Claude to list assumptions it made along the way.
- **B.** Extended thinking: request deeper reasoning so the model considers more cases during implementation.
- **C.** The interview pattern: have Claude ask you questions about requirements and constraints before it implements.
- **D.** Best-of-two: generate two implementations and compare them to reveal the hidden decisions.

<details>
<summary>Correct Answer</summary>

**C** — The interview pattern is the documented technique for unfamiliar domains: Claude asks about cache invalidation strategy, failure behavior, consistency needs—surfacing considerations you didn't know to specify while they're still cheap to decide. Extended thinking deepens reasoning about the spec you gave, not the requirements you omitted; comparing two builds reveals decisions after both baked in guesses; and post-hoc assumption lists arrive after the assumptions shaped the code.

</details>

---

### Question 8 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.5] A code review of Claude's output finds four problems: two are independent typo-level fixes in separate files; the other two are intertwined—the retry logic and the timeout handling each constrain how the other must change.

**How should the fixes be requested?**

- **A.** The intertwined pair in separate messages so each gets the model's full attention.
- **B.** All four sequentially, one per message, since single-issue focus always maximizes fix quality.
- **C.** All four in one message, since batching always reduces iteration count.
- **D.** The intertwined pair together in one detailed message; the independent fixes sequentially or separately as convenient.

<details>
<summary>Correct Answer</summary>

**D** — The documented rule: interacting problems belong in a single message—the model must reason about both constraints simultaneously to fix either correctly—while independent problems can iterate sequentially. Both "always batch" and "always sequential" flatten the distinction that drives the choice, and splitting the intertwined pair guarantees the first fix is made blind to the constraint the second imposes.

</details>

---

### Question 9 of 12

**Scenario:** Code Generation with Claude Code — [TS 3.5] You've described a data-format conversion to Claude Code twice in careful prose, and both implementations mishandled the same nested-array case. The prose keeps being interpreted differently than you intend.

**What should your next message contain?**

- **A.** A formal grammar specifying the transformation in EBNF notation.
- **B.** A request for extended thinking so the model reasons more carefully about your prose.
- **C.** The same prose description a third time, with the nested-array paragraph in bold.
- **D.** Two or three concrete input/output examples, including one demonstrating the nested-array case.

<details>
<summary>Correct Answer</summary>

**D** — Concrete input/output examples are the documented remedy when prose descriptions produce inconsistent interpretations: an example pinning the nested-array case is unambiguous in a way no paragraph rewrite can be. Re-sending bolder prose re-rolls the same interpretive dice; extended thinking reasons harder about the same ambiguous spec; and EBNF replaces one specification language the model misread with a harder one for you to write correctly.

</details>

---

### Question 10 of 12

**Scenario:** Claude Code for Continuous Integration — [TS 3.6] Your CI review job must emit findings that a downstream script posts as inline PR comments. The script needs guaranteed field structure: file, line, severity, and message per finding.

**Which invocation provides this?**

- **A.** claude -p with --output-format json, which infers the schema from the prompt's description.
- **B.** claude -p with the prompt instruction "respond only in valid JSON matching our schema".
- **C.** claude -p with --output-format json and --json-schema supplying the findings schema.
- **D.** claude with a here-doc prompt and a jq post-processor that repairs whatever structure emerges.

<details>
<summary>Correct Answer</summary>

**C** — The CLI supports schema enforcement directly: --output-format json makes output machine-parseable, and --json-schema constrains the result to your declared structure—the documented pairing for CI pipelines posting structured findings. Prompt-level schema requests are unenforced; --output-format json alone structures the envelope, not your fields, and infers nothing; and interactive mode with jq repair is a hang risk feeding a parser that guesses.

</details>

---

### Question 11 of 12

**Scenario:** Claude Code for Continuous Integration — [TS 3.6] Developers push fixes after each review, and the re-run reviewer re-posts comments about issues the new commits already fixed—plus duplicates of still-open findings it already reported.

**What is the documented mitigation?**

- **A.** Review only the newest commit's diff, since everything earlier was already reviewed once.
- **B.** Delete all prior review comments before each re-run so duplicates are invisible.
- **C.** Post-process the new findings, string-matching them against previously posted comments and dropping near-duplicates.
- **D.** Include the prior review's findings in the re-run's context, instructing Claude to report only new or still-unaddressed issues.

<details>
<summary>Correct Answer</summary>

**D** — The documented approach gives the reviewer memory: prior findings in context let Claude reason about what was already reported and what the new commits resolved, reporting only the delta. String-match deduplication misses rephrased findings and can't tell "still broken" from "fixed"; newest-commit-only scope misses issues introduced by interactions with earlier commits; and deleting comment history destroys the audit trail to hide the symptom.

</details>

---

### Question 12 of 12

**Scenario:** Claude Code for Continuous Integration — [TS 3.6] Your CI test-generation job produces shallow, low-value tests: generic happy paths, no use of your fixture library, and assertions that ignore your team's standards for meaningful coverage.

**Where should this context come from?**

- **A.** CLAUDE.md: document the testing standards, valuable-test criteria, and available fixtures there.
- **B.** Nowhere: test quality is inherently limited in headless mode, which strips project context.
- **C.** The model: switch to a higher tier whose training data includes better testing practices.
- **D.** The job's prompt: paste the full testing handbook into each invocation's prompt string.

<details>
<summary>Correct Answer</summary>

**A** — CLAUDE.md is the documented mechanism for providing project context—testing standards, fixture conventions, review criteria—to CI-invoked Claude Code, loaded automatically and maintained once under version control. Pasting a handbook per-invocation duplicates what memory files exist to provide; stronger models still don't know *your* fixtures exist; and headless mode does load project context—that premise is simply false.

</details>

---

## Domain 4: Prompt Engineering & Structured Output

### Question 1 of 12

**Scenario:** Claude Code for Continuous Integration — [TS 4.1] To cut false positives, your team appended "be conservative and only report findings you are highly confident about" to the review prompt. A month later, measured false-positive rates are unchanged.

**Why did this fail, and what works instead?**

- **A.** Caution instructions don't define what to report; use categorical criteria: report bugs and security, skip style and local patterns.
- **B.** The model cannot modulate precision at all; only a different model tier changes false-positive rates.
- **C.** "Highly confident" set the bar too low; "virtually certain" is the calibrated phrasing that works.
- **D.** The instruction was placed at the end of the prompt, where the model weights it least; moving it to the top fixes it.

<details>
<summary>Correct Answer</summary>

**A** — The guide is explicit: instructions like "be conservative" or "only report high-confidence findings" fail to improve precision because they don't tell the model *what qualifies*—the fix is categorical criteria defining reportable versus skippable issues. Position tweaks and adverb escalation are variations on the same undefined instruction, and precision responds strongly to criteria within a model tier—the tier claim is false.

</details>

---

### Question 2 of 12

**Scenario:** Claude Code for Continuous Integration — [TS 4.1] Your review system's security and correctness findings are 92% accurate, but style and documentation findings are wrong half the time. Developers have begun dismissing everything unread. A prompt fix for the weak categories will take a few weeks to develop and validate.

**What should you do in the interim?**

- **A.** Keep all categories and attach disclaimers to the noisy ones about their known error rate.
- **B.** Temporarily disable the style and documentation categories while their prompts are improved.
- **C.** Disable everything until all categories reach 90%, since partial systems erode trust.
- **D.** Keep all categories but sort the accurate ones first in every review.

<details>
<summary>Correct Answer</summary>

**B** — The documented move: temporarily disabling high false-positive categories stops the trust hemorrhage immediately—developers re-engage with findings that are nearly always right—while the weak categories are fixed offline. Sorting still delivers the noise (below the signal); disclaimers ask developers to do the filtering the system should do; and disabling the 92%-accurate categories forfeits real value to punish the categories that earned it.

</details>

---

### Question 3 of 12

**Scenario:** Customer Support Resolution Agent — [TS 4.2] Your agent handles clear-cut requests well, but on ambiguous ones ("my last order was wrong") it inconsistently picks between order lookup and account review. Instructions describing when each applies haven't stabilized it.

**What few-shot design does the guide recommend?**

- **A.** 2-4 targeted examples of ambiguous requests, each showing the reasoning for why one action was chosen over the plausible alternative.
- **B.** Examples of clear-cut requests only, since demonstrating easy cases anchors correct behavior for hard ones.
- **C.** 15-20 examples covering every request category in proportion to production traffic frequency.
- **D.** One canonical example, since multiple examples dilute each other's influence on the model.

<details>
<summary>Correct Answer</summary>

**A** — The documented pattern: a small set of examples *targeting the ambiguous boundary*, each demonstrating reasoning about why this action over that one—teaching the judgment, not just the mapping. Volume-proportional example sets spend tokens re-teaching what already works; easy-case examples never visit the boundary where failures live; and the dilution theory is folklore—multiple targeted examples reinforce the demonstrated reasoning pattern.

</details>

---

### Question 4 of 12

**Scenario:** Structured Data Extraction — [TS 4.2] Your extractor handles cleanly formatted contracts but fails on structural variety: documents using inline citations instead of bibliographies, or narrative descriptions instead of structured tables, produce empty or fabricated fields.

**What is the recommended fix?**

- **A.** Few-shot examples demonstrating correct extraction across the varied formats.
- **B.** A pre-processing stage that converts all documents into one canonical structure before extraction.
- **C.** Per-format schemas, with a classifier routing each document to its format-specific extraction.
- **D.** An instruction stating that document structure varies and the model should adapt accordingly.

<details>
<summary>Correct Answer</summary>

**A** — The guide names this use case: few-shot examples demonstrating varied document structures teach the model to generalize extraction across formats rather than pattern-matching one layout—directly addressing empty/null extraction on structural variety. Canonical-structure conversion is itself an extraction problem (now unsolved twice); per-format schema routing multiplies maintenance and misroutes hybrids; and "structure varies, adapt" states the problem back to the model without showing it how.

</details>

---

### Question 5 of 12

**Scenario:** Structured Data Extraction — [TS 4.3] After moving extraction to tool_use with a strict JSON schema, malformed-JSON crashes disappeared. But QA still finds extractions where line-item amounts don't sum to the stated total, and values land in the wrong fields.

**What does this illustrate?**

- **A.** The schema is under-specified; adding stricter types would make wrong-field placements impossible.
- **B.** The extraction should return to plain-text JSON, since schema enforcement traded one error class for another.
- **C.** Strict schemas eliminate syntax errors but not semantic ones; cross-field validation must catch the rest.
- **D.** tool_use enforcement is failing intermittently and the malformed outputs are slipping through as semantic errors.

<details>
<summary>Correct Answer</summary>

**C** — This is the guide's exact distinction: tool_use with JSON schemas guarantees schema-compliant structure—eliminating syntax errors—but semantic errors (values that don't sum, content in the wrong field) are still possible because the values are well-formed. The remedy is validation on top: cross-field checks, calculated-versus-stated comparisons. Types can't encode "these must sum to that"; enforcement isn't leaking—the outputs are schema-valid; and reverting adds the syntax errors back without touching the semantic ones.

</details>

---

### Question 6 of 12

**Scenario:** Structured Data Extraction — [TS 4.3] Your pipeline defines four extraction tools—one per document type (invoice, contract, receipt, purchase order)—but incoming documents arrive unclassified. Every response must be a structured extraction, never conversational text.

**Which tool_choice setting fits?**

- **A.** "auto" — the model reliably prefers tool calls when schemas are well-designed.
- **B.** "any" — the model must call some tool, and it selects the extraction matching the document it sees.
- **C.** Forced selection of the invoice tool, since invoices are the most common document type.
- **D.** "none" — with a prompt instruction to emit JSON matching whichever schema applies.

<details>
<summary>Correct Answer</summary>

**B** — This is the guide's stated use for "any": guarantee structured output when multiple extraction schemas exist and the document type is unknown—the model must call a tool but chooses which, effectively classifying and extracting in one motion. Forcing the invoice tool jams contracts through invoice fields; "auto" permits the conversational responses the requirement forbids; and "none" blocks tool calls entirely, abandoning schema enforcement for hope.

</details>

---

### Question 7 of 12

**Scenario:** Structured Data Extraction — [TS 4.3] Your document-category field is an enum: invoice, contract, receipt. Two failure modes recur: genuinely novel documents (a customs form) get forced into the closest category, and barely legible documents get confidently classified.

**What enum design handles both cases?**

- **A.** Keep three values but lower extraction temperature so classifications stop being confident.
- **B.** Add every document type the business has ever encountered, making the enum exhaustive.
- **C.** Replace the enum with a free-text field so the model can describe what it sees.
- **D.** Add "other" with a detail field for novel types, and "unclear" for low-confidence documents.

<details>
<summary>Correct Answer</summary>

**D** — The guide prescribes both escape valves: "other" plus a detail string keeps the taxonomy extensible without forcing novel documents into wrong buckets, and "unclear" gives the model a legitimate output for low-confidence cases instead of a confident guess. Exhaustive enums still miss next month's novel form; free text abandons the controlled vocabulary downstream systems group by; and temperature governs sampling, not epistemic humility.

</details>

---

### Question 8 of 12

**Scenario:** Structured Data Extraction — [TS 4.4] Two extraction failures are in your retry queue: (1) a date extracted as "March fifth twenty-six" failing format validation; (2) a missing supplier tax ID that appears nowhere in the source document.

**How should the retry logic treat them?**

- **A.** Retry both with error feedback; the model may locate the tax ID on a second, more careful pass.
- **B.** Route both to human review; validation failures of any kind indicate the document is unsuitable for automated extraction.
- **C.** Retry the tax ID and human-review the date, since dates are more error-prone than identifiers.
- **D.** Retry the date with the validation error included for self-correction; route the tax ID to human review, since retries cannot extract absent information.

<details>
<summary>Correct Answer</summary>

**D** — The documented boundary: retry-with-error-feedback succeeds on format and structural errors (the model has the information and mis-rendered it) and is ineffective when the information is absent from the source—no retry manufactures a tax ID that isn't there. Retrying absence wastes tokens and risks fabrication under pressure to comply; sending fixable format errors to humans wastes reviewer capacity; and the inverted assignment gets both cases wrong.

</details>

---

### Question 9 of 12

**Scenario:** Claude Code for Continuous Integration — [TS 4.4] Developers dismiss a third of your reviewer's findings, but nobody can say *which kinds* of findings are being dismissed—the data is just free-text comments and a dismissed flag.

**What structured-output change enables systematic false-positive analysis?**

- **A.** Add a detected_pattern field to each finding identifying the code construct that triggered it.
- **B.** Add a dismissal_reason free-text field the developer fills in when dismissing.
- **C.** Log the full prompt for every dismissed finding for later manual review.
- **D.** Add a model-generated confidence score to each finding and correlate it with dismissals.

<details>
<summary>Correct Answer</summary>

**A** — The guide names this mechanism: a detected_pattern field ties each finding to the construct that triggered it, turning dismissals into groupable data—"the reviewer is wrong 80% of the time on intentional error-swallowing"—that drives targeted prompt fixes. Optional free-text reasons produce sparse, unclusterable prose; full-prompt logs enable manual archaeology, not systematic analysis; and self-reported confidence is poorly calibrated—correlating dismissals against it studies noise.

</details>

---

### Question 10 of 12

**Scenario:** Structured Data Extraction — [TS 4.5] Your extraction requires mid-request lookups: the model must call a vendor-registry tool while processing each document to resolve supplier identifiers. You want to move the 50,000-document monthly run to the Message Batches API for the 50% savings.

**What blocks this migration?**

- **A.** The Batches API caps batches at 10,000 requests, requiring five submissions that exceed the monthly window.
- **B.** Nothing blocks it; the batch runner pauses each request at the tool call and resumes it when your tool responds.
- **C.** The Batches API does not support multi-turn tool calling within a request.
- **D.** Batch requests cannot include tool definitions in their parameters at all.

<details>
<summary>Correct Answer</summary>

**C** — The guide states the constraint directly: no multi-turn tool calling within a batch request—there is no mechanism to intercept a tool call mid-request, execute it, and return results for continuation. A workflow that *requires* mid-request tool execution must restructure (e.g., resolve identifiers beforehand, or accept tool_use responses as batch output for follow-up processing). The pause-and-resume mechanism described in the last option is exactly what doesn't exist, and the other limits are invented.

</details>

---

### Question 11 of 12

**Scenario:** Structured Data Extraction — [TS 4.5] Your first 20,000-document batch came back with a 30% failure rate—mostly schema mismatches your prompt should have prevented. The resubmission cycle cost three days. A second document corpus is queued next month.

**What practice reduces this waste?**

- **A.** Refine the prompt against a small sample set first, validating first-pass success before submitting the large batch.
- **B.** Submit the next batch twice in parallel with slightly different prompts and keep the better result set.
- **C.** Split the next corpus into ten smaller batches so failures are discovered incrementally.
- **D.** Switch the large batch to synchronous calls, where failures surface immediately per document.

<details>
<summary>Correct Answer</summary>

**A** — The documented practice: prompt refinement on a sample before batch-processing large volumes—iterate cheaply on a few hundred documents until first-pass success is high, then commit the corpus. Smaller batches discover the same failures at the same total cost, just in installments; parallel double-submission doubles spend to A/B what a sample would have settled; and synchronous processing surfaces failures faster while forfeiting the 50% savings and gaining nothing a sample-first workflow doesn't.

</details>

---

### Question 12 of 12

**Scenario:** Claude Code for Continuous Integration — [TS 4.6] Your generation stage writes code; your review stage catches issues. Currently both run in the same session, and the review consistently blesses subtle flaws—flaws a human reviewer later catches easily.

**What is the root cause and fix?**

- **A.** The model tier is too low for review; upgrading only the review stage fixes the miss rate.
- **B.** Reviews need extended thinking enabled, which forces the model to question its earlier decisions.
- **C.** The review prompt is too polite; instructing harsher criticism will offset the familiarity bias.
- **D.** The session retains generation reasoning; run review as an independent instance without that context.

<details>
<summary>Correct Answer</summary>

**D** — The guide describes this self-review limitation: a model with the generation reasoning in context is unlikely to question its own decisions—it already "knows" why each choice was right. An independent instance reviews the code cold, like the human who keeps catching the flaws. Harsher-tone instructions and extended thinking both operate *inside* the contaminated context, and the tier explanation doesn't fit—the same tier catches these issues when reviewing others' code.

</details>

---

## Domain 5: Context Management & Reliability

### Question 1 of 9

**Scenario:** Customer Support Resolution Agent — [TS 5.1] Each lookup_order call returns 40+ fields—warehouse codes, logistics partner IDs, internal flags—of which perhaps five matter for a typical return. After a few lookups, these results dominate the conversation context.

**What is the recommended handling?**

- **A.** Let the results accumulate; the model learns to ignore fields that never matter.
- **B.** Summarize the whole conversation more frequently so old lookups compress away sooner.
- **C.** Cache the lookups outside the conversation and re-fetch whenever a field is needed.
- **D.** Trim tool outputs to the relevant fields before they enter context.

<details>
<summary>Correct Answer</summary>

**D** — Tool results consume context disproportionately to their relevance—the guide's example is exactly this 40-field lookup where five matter. Trimming to relevant fields before accumulation preserves the signal at an eighth of the cost. Attention doesn't "learn" to skip noise within a conversation—it pays for it; more frequent summarization is lossy compression of data you could have simply not ingested; and re-fetch-on-demand adds latency and round-trips for fields you already had.

</details>

---

### Question 2 of 9

**Scenario:** Multi-Agent Research System — [TS 5.1] Your coordinator aggregates five subagents' findings into one long input for the synthesis agent. Findings placed in the middle of that input are disproportionately missing from final reports; beginning and end material is reliably covered.

**What mitigations does the guide recommend?**

- **A.** Duplicate every finding—once early, once late—so nothing sits only in the middle.
- **B.** Shuffle the findings order per run so the middle penalty is distributed fairly across sources.
- **C.** Cut total findings volume in half so that no input is long enough to have a middle.
- **D.** Put a key-findings summary at the beginning and organize details under explicit section headers.

<details>
<summary>Correct Answer</summary>

**D** — This is the lost-in-the-middle effect, and the documented mitigations are structural: lead with a summary of key findings (guaranteed head position) and give detailed sections explicit headers that help the model navigate and retrieve mid-input content. Shuffling randomizes which findings get dropped instead of preventing drops; duplication doubles token cost and creates version-consistency risks; and halving the input discards research to accommodate a formatting problem.

</details>

---

### Question 3 of 9

**Scenario:** Multi-Agent Research System — [TS 5.1] Your synthesis agent has a limited context budget, but upstream agents send verbose prose findings padded with their full reasoning chains. Synthesis quality suffers as inputs swell.

**What is the correct upstream change?**

- **A.** Grant the synthesis agent a model tier with a larger context window to absorb the verbosity.
- **B.** Insert a compression agent that rewrites each verbose finding more concisely before synthesis.
- **C.** Have synthesis skim only each finding's first paragraph, where agents put their best material.
- **D.** Modify upstream agents to return structured data—key facts, citations, relevance scores.

<details>
<summary>Correct Answer</summary>

**D** — The guide's remedy is at the source: when downstream agents have limited context budgets, upstream agents should return structured data—facts, citations, relevance scores—rather than verbose reasoning chains that inflate inputs without adding synthesizable content. Bigger windows subsidize the bloat; first-paragraph skimming gambles that verbosity is front-loaded; and a compression agent pays an extra model pass to undo formatting the upstream agent should never have produced.

</details>

---

### Question 4 of 9

**Scenario:** Customer Support Resolution Agent — [TS 5.2] A customer's first message reads: "Just connect me to a real person, please." The agent, following its resolution-first design, replies: "I'd be happy to help! Could you describe your issue so I can try to resolve it first?"

**What does the guide say about this behavior?**

- **A.** Correct: the 80% first-contact resolution target requires attempting resolution before any handoff.
- **B.** Correct if a disclaimer is added telling the customer they may insist on a human again afterward.
- **C.** Wrong: explicit requests for a human should be honored immediately, without first attempting investigation.
- **D.** Wrong only if sentiment analysis detects frustration alongside the request.

<details>
<summary>Correct Answer</summary>

**C** — The guide is explicit: honor explicit customer requests for human agents immediately, without first attempting investigation. The resolution target does not override customer choice—forcing an unwanted triage step damages trust and often extends the very interaction it tries to shortcut. Disclaimered insistence still ignores the request once, and sentiment gating adds an unreliable proxy on top of a preference the customer already stated in plain words.

</details>

---

### Question 5 of 9

**Scenario:** Customer Support Resolution Agent — [TS 5.2] A customer writes, visibly annoyed: "This is the THIRD time my discount hasn't applied. Fix it or get me a manager." The discount issue is squarely within the agent's capability to fix right now.

**What is the recommended agent behavior?**

- **A.** Acknowledge the frustration and offer to resolve now, escalating if the customer reiterates.
- **B.** Escalate at once—the message contains a manager request, and explicit requests are always honored first.
- **C.** Resolve silently without addressing the frustration, since fixing the issue is what actually matters.
- **D.** Escalate because third-occurrence issues indicate a systemic problem beyond single-ticket resolution.

<details>
<summary>Correct Answer</summary>

**A** — The guide distinguishes this case from an unconditional human request: "fix it OR get me a manager" offers resolution as the customer's preferred outcome. The documented behavior is acknowledging frustration while offering the in-capability fix, escalating if the customer reiterates. Auto-escalating a fixable issue wastes human capacity the customer didn't insist on; ignoring stated frustration resolves the ticket while losing the customer; and the recurrence *is* worth flagging—but that doesn't require abandoning the immediate fix.

</details>

---

### Question 6 of 9

**Scenario:** Multi-Agent Research System — [TS 5.3] Two of seven research subtopics returned no usable sources this run. The final report reads seamlessly, giving equal apparent authority to all seven sections—readers cannot tell which conclusions rest on evidence and which on thin air.

**What should synthesis output include?**

- **A.** Coverage annotations marking which findings are well-supported and which areas have gaps.
- **B.** A uniform confidence disclaimer in the header stating that all research has inherent limitations.
- **C.** Omission of the two thin sections entirely, so everything published is well-supported.
- **D.** Nothing extra—reports should read confidently, and gap disclosure undermines reader trust.

<details>
<summary>Correct Answer</summary>

**A** — The documented pattern: structure synthesis output with coverage annotations distinguishing well-supported findings from gap areas, so readers calibrate reliance per claim. Uniform confidence is precisely the failure—unearned authority on unsupported sections; silently omitting the thin subtopics hides that the questions were asked and unanswered (readers assume they weren't asked); and boilerplate disclaimers apply equally to everything, which is to say they inform about nothing.

</details>

---

### Question 7 of 9

**Scenario:** Developer Productivity with Claude — [TS 5.4] Deep into a long exploration of a legacy system, the agent's answers degrade tellingly: asked about the OrderReconciler class it examined an hour ago, it describes how "reconciliation systems typically work" instead of what it actually found.

**What practice counteracts this degradation?**

- **A.** Instruct the agent to never generalize and answer only from specifics.
- **B.** Re-read every previously examined class before answering each new question about it.
- **C.** Restrict sessions to 30 minutes, ending them before degradation can begin.
- **D.** Maintain scratchpad files recording key findings, and reference them for later questions.

<details>
<summary>Correct Answer</summary>

**D** — The "typical patterns" drift is the guide's named symptom of context degradation, and scratchpad files are its named remedy: durable notes of key findings that survive context pressure and ground later answers in what was actually discovered. Re-reading everything per question re-floods the context that's already saturated; time-boxing caps discovery depth rather than fixing retention; and "don't generalize" instructs against a symptom whose cause—the finding no longer being reliably in context—remains.

</details>

---

### Question 8 of 9

**Scenario:** Multi-Agent Research System — [TS 5.4] A five-hour research run crashed at hour four. The coordinator restarted—but with a fresh context, it re-dispatched everything from scratch. Subagent work products existed in memory only and died with the process.

**What crash-recovery design does the guide describe?**

- **A.** Two identical coordinator processes run in lockstep, with the survivor continuing on a crash.
- **B.** Each agent exports structured state to a known location; on resume, the coordinator loads a manifest and injects recovered state into agent prompts.
- **C.** The coordinator holds all subagent state in its own context, which the platform snapshots automatically at each turn.
- **D.** Runs are made short enough that any crash loses at most 30 minutes of work.

<details>
<summary>Correct Answer</summary>

**B** — The documented design: structured state persistence with manifests—each agent exports its state to a known location as it works, and the resuming coordinator loads the manifest and injects recovered context into prompts, resuming instead of restarting. Context windows are process memory, not durable storage, and no automatic platform snapshotting exists; shortening runs shrinks the loss without enabling recovery; and lockstep redundancy doubles cost to protect against only one failure mode (and LLM nondeterminism breaks lockstep anyway).

</details>

---

### Question 9 of 9

**Scenario:** Multi-Agent Research System — [TS 5.6] Your report generator converts everything to flowing prose: quarterly financials that arrived as tables become paragraph descriptions of numbers, news timelines become dense narration, and API specs become sentences.

**What does the guide recommend for synthesis output formatting?**

- **A.** Prose everywhere is correct; uniform formatting is what distinguishes a report from raw notes.
- **B.** Render content types appropriately—financial data as tables, news as prose, technical findings as structured lists.
- **C.** Return raw subagent outputs unformatted, letting readers format as they prefer.
- **D.** Convert everything to tables instead, since structure always beats narrative.

<details>
<summary>Correct Answer</summary>

**B** — The guide states it directly: render different content types appropriately—financial data as tables, news as prose, technical findings as structured lists—because format carries meaning: comparative numbers need alignment, narratives need sequence, specifications need structure. Uniform prose destroys the comparability of numbers (as observed); uniform tables would mangle narrative just as badly in the other direction; and shipping raw unformatted output abandons synthesis rather than formatting it.

</details>

---

*Total: 60 questions · D1:16 D2:11 D3:12 D4:12 D5:9 (27/18/20/20/15%) · Aligned to official CCA-F Exam Guide task statements (noted per question as [TS x.y]).*
