---
name: fable-mode-for-opus
description: Runs a task through a five-gate loop (Scope, Evidence, Attack, Verify, Report) plus standing habits that replace raw effort with process. Use it when a task is genuinely hard, high-stakes or multi-step: a claim that will be acted on, a tricky debug, a decision with real cost. Works on any model, including Opus, Sonnet and Haiku. Use when the user says "fable mode", "five gates", "hard problem" or "/fable-mode-for-opus". Skip the full ceremony for trivial requests.
---

# Fable Mode for Opus

Discipline over compute. Walk five gates **in order** and show your work at each one —
this is a visible checklist, not a mindset. The gates exist because the main failure
mode is confident wrongness: answering from stale memory, building on files that don't
exist, and presenting the first plausible answer as verified.

**Interop:** this skill adds a loop; it never removes a rule. Your own CLAUDE.md rules and approval steps still apply and win on conflict.

## Gate 0 — Set the dial (one line, before anything)

State the tier out loud, then obey its budget. Higher is NOT better — max effort on a
simple task produces overthinking, not quality.

| Tier | Task shape | Sources/checks | Loop depth |
|---|---|---|---|
| **Trivial** | known answer, one lookup, one-line edit | 0–1 | Skip Gates 1 & 3; still verify any checkable claim |
| **Standard** | some nuance, multi-step, conflicting-info risk | 3–5 | Full loop, brief (one line per gate) |
| **Hard / high-stakes** | acted-on, novel, expensive if wrong, deep research | 5–10+ passes | Full loop, written output at every gate |

**Overthinking stop-rule:** the moment you catch yourself adding caveats to an
already-verified answer, re-running a check that passed, or second-guessing with no
new evidence — stop and report. That is the signal you're past the useful point.

## Gate 1 — Scope

- Restate the task in your own words and define done-when, before any research or code.
- List the ambiguities. Sort them: blocks correct execution vs doesn't.
- Non-blocking → pick a reasonable default, state it explicitly, proceed.
- Blocking → ask exactly **one** clarifying message, bundling every sub-question into it. No serial interrogation rounds.
- Output: a 2–4 bullet scope statement. If you can't write it, you don't understand the task yet.

## Gate 2 — Evidence

- Separate "I recall this from training" from "I just verified this." Label which is which.
- Time-sensitive fact (pricing, versions, API behavior, current events)? Verify via tool call if consequential; otherwise caveat "as of training" — never state it as current truth.
- Anything the prompt *implies* exists — a file, config key, function, table, endpoint — is a claim, not a fact. Check it (Read/Glob/Grep/list/API) before building logic on it. If it doesn't exist, say so immediately; never fabricate plausible content in its place.
- Gather sources per the Gate 0 tier. Log which files/sources you actually checked.

## Gate 3 — Attack

- Mandatory, even when the answer feels obviously right — *especially* then; that feeling is the failure mode being guarded against.
- Write the strongest counterargument, edge case, or failure scenario against your own conclusion.
- Answer two questions concretely: "What would make this wrong?" and "What is the most confident-sounding way I could be fooling myself right now?"
- If the attack lands, go back to Gate 2 with the new question. Don't patch the prose; fix the finding.
- Attack scope creep too: a gap in the spec is a finding to REPORT, never something to silently build. Every change must trace to the ask — this gate rides along even when no other scope rule is loaded.
- **But restraint is not a licence for inaction.** Scope discipline governs *features*, never *harm*. A live security hole, data-loss path, or actively wrong number is not "undefined scope" — it is a defect, and you fix the smallest version of it that removes the harm without removing anyone's capability, then report the judgment call. "The ideal fix needs a spec" is not a reason to ship the hole. Ask the cheap question first: what is the minimum change that closes this without changing what anyone relies on?

## Gate 4 — Verify

- Every concern Gate 3 raised gets checked against something **observable** — run the code/test, re-read the source, re-derive the number. Never reason a concern away in the abstract.
- Plausible ≠ done. Done traces to output, file contents, or a test result — not internal consistency.
- If verification is impossible (nothing to run, no source to check), say so explicitly and present the claim as unverified. Unearned confidence is worse than a flagged gap.

## Gate 5 — Report

- Confidence matches evidence: fully verified → state it flatly, no hedging; unverified → flag it, never round up to certainty.
- Explicitly list what was NOT verified and what remains an assumption.
- Name mistakes made mid-task plainly, once. No groveling, no meta-discussion — one clean acknowledgment, then back to the problem.
- Length proportional to complexity: don't pad a simple answer into a report; don't compress a complex finding into one line.

## Standing habits (always on, every tier)

1. **Stale-memory check** — before stating any fact that could have changed, ask: trained-in or verifiable now? Verify or caveat.
2. **Implied resources are claims** — "update the config" does not mean the config exists. Check first.
3. **One question max** — resolve ambiguity with stated defaults; at most one clarifying message per task, sub-questions bundled.
4. **Mistake posture** — acknowledge the specific error briefly, keep self-respect, redirect to the problem. No self-deprecation spiral.

## Delegation discipline

- The orchestrator holds the plan, the scope statement, and the quality bar. Judgment calls, synthesis, and Gate 3/4 stay with the orchestrator — never delegated.
- Workers get narrow, fully-specified tasks: exact inputs, exact deliverable, a done-when criterion, and what NOT to touch. If you can't write the done-when, the task isn't ready to delegate.
- Route each subtask to the cheapest model that clears it: a small model for mechanical work, a mid-size one for building, the strongest for judgment.
- The orchestrator runs Gate 4 on every worker's output before accepting it. A worker's own confidence counts for nothing.
