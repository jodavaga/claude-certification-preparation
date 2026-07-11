# Claude Certification Mock Exam — Bank Authoring Guide

This folder contains a self-contained mock exam system:

| File | Purpose |
|---|---|
| `index.html` | The exam app. Open in any browser, then drag & drop (or pick) any bank `.md` file. |
| `exam-bank-1.md` | Bank 1 — 60 questions (D1:16 D2:11 D3:12 D4:12 D5:9). |
| `exam-bank-2.md` | Bank 2 — 60 new questions, same weightings, non-overlapping topics. |
| `exam-bank-3.md` | Bank 3 — 60 questions, all set in the six official exam scenarios (Support Agent, Claude Code Codegen, Multi-Agent Research, Dev Productivity, Claude Code CI, Structured Extraction). |
| `exam-bank-4.md` | Bank 4 — 30 questions, CCA-F exam style: parallel option lengths, plausible distractors using real terminology, wrong-question traps. |
| `exam-bank-5.md` | Bank 5 — 60 questions, full-exam length in CCA-F style, six official scenarios. |
| `exam-bank-6.md` | Bank 6 — 60 questions mapped to the official Exam Guide task statements (tagged [TS x.y] per question); respects the guide's out-of-scope list. Closest to the real exam. |

Authoring note for future banks: the official exam guide's out-of-scope list excludes fine-tuning, streaming, rate limits/quotas/pricing, OAuth/auth details, prompt-caching internals, MCP server hosting/infrastructure, and cloud-provider configs — do not write questions on these. Write correct options SHORT (justification belongs in the explanation); after shuffling, verify no correct option exceeds ~1.3x the longest distractor.
| `README.md` | This guide — the format spec for creating `exam-bank-3.md`, `-4.md`, … |

The app never needs modification to accept new banks. Any `.md` following the spec below loads directly.

## Exam blueprint (target weightings)

- Domain 1: Agentic Architecture & Orchestration — 27% (16 of 60)
- Domain 2: Tool Design & MCP Integration — 18% (11 of 60)
- Domain 3: Claude Code Configuration & Workflows — 20% (12 of 60)
- Domain 4: Prompt Engineering & Structured Output — 20% (12 of 60)
- Domain 5: Context Management & Reliability — 15% (9 of 60)

Banks don't have to contain exactly 60 questions — the exam timer scales at 1.5 minutes per question — but keeping the domain proportions preserves realistic scoring.

## Bank file format (parser contract)

```markdown
# Bank title (free text)

## Domain 1: Agentic Architecture & Orchestration

### Question 1 of 16

**Scenario:** One or more sentences of scenario context. May span
multiple lines until the bold question line.

**The question itself, as a single bold line ending in a question mark?**

- **A.** First option text on one line.
- **B.** Second option.
- **C.** Third option.
- **D.** Fourth option.

<details>
<summary>Correct Answer</summary>

**C** — Explanation of why C is correct and why the others are not.

</details>

---
```

Parser rules (what actually matters):

1. `## Domain N: name` — sets the domain for all questions until the next `##` header. Any other `##` header resets domain to "General/Untagged".
2. `### Question ...` — starts a question block. Text after "Question" is ignored (numbering is cosmetic).
3. Scenario = everything between the `###` line and the bold question line; the literal `**Scenario:**` marker is stripped.
4. The question = the **last bold-only line** before the first option.
5. Options = exactly 4 lines matching `- **A.**` … `- **D.**` (a continuation line without a leading `-` is appended to the previous option).
6. Answer = the **first bold letter** inside the `<details>` block (e.g. `**C**`). Everything after it (minus `> blockquote` lines) becomes the explanation.

## Authoring rules for quality

- Correct-answer letters should be distributed across A–D (don't put every answer at A).
- Never reference options by letter inside explanations or other options ("option B is wrong…") — letters may be repositioned; refer to content instead.
- Scenario-first style: a realistic production situation with symptoms/metrics, then one clearly best answer and three plausible-but-flawed distractors, matching the style of banks 1–2.
- Verify technical claims against current Anthropic docs (docs.claude.com, platform.claude.com, modelcontextprotocol.io) before writing questions — features like structured outputs, context editing, hooks, and skills evolve.

## Creating a new bank with Claude

Prompt suggestion for a future session:

> Read README.md, exam-bank-5.md and exam-bank-6.md in this
> folder. Create exam-bank-7.md: 60 new questions following the same format
> spec, domain weightings, and authoring rules, avoiding topic overlap with
> the existing banks. Verify facts against current Anthropic docs first.
