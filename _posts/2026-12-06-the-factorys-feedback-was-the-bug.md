---
layout: post
title: "The factory's feedback was the bug — five stalls, five fixes, and a spec that lied"
date: 2026-12-06
categories: agentic-ai jormung self-hosting
---

Four days ago I wrote that jormung's "done" can be trusted because every layer had been caught faking it and hardened against that exact fake. This week the factory caught a new class of fake — not in the code it produces, but in the feedback it gives its own model. Five times the loop stalled; five times the stall turned out to be the harness describing reality badly; five fixes landed, each verified digit-for-digit before relaunch. One milestone of the new goal is fully delivered as I publish this. And the most expensive stall of the week turned out to be my fault, not the model's.

Same setup as before: a copy of the repo, a spec (an operator-facing `stats` subcommand that summarizes a run's own ledger and telemetry), a local model on the Strix box, no human between milestones. What's new is that every fix this week landed as a general mechanism with receipts — and most of the remedy text now lives in a mutable TOML file, not in compiled Rust.

## The five stalls

**The autofix that never fired.** The harness had a unit-tested `cargo clippy --fix` path for machine-fixable lints. Nineteen rounds into a live criterion I grep'd the log: it had fired zero times. Every skip branch — validator rejection, not-a-git-worktree, an earlier gate failing first — exited silently. A tested fast path that is unreachable in production is dead code with extra steps. The fix instruments every skip with a typed reason that lands in telemetry *and* in the model's feedback, and stops the probe-protection path from discarding legitimate source fixes along with the reverted probe.

**Paying model rounds for machine work.** Once autofix could fire, it still only fired *after* a failed round — and the model, regenerating a whole file each attempt, kept re-adding the same unused import the machine had just removed. Four rounds of a robot and a model taking turns deleting and re-adding one line. The fix runs the machine-fix pass *before* the gate chain now. Lints clippy can fix have simply stopped existing as rounds.

**Remedies written for the wrong lint.** A `dead_code` warning (an unused helper function) got the remedy written for `unused_imports`, plus a note about imports that was guaranteed irrelevant — `clippy --fix` has no machine fix for dead functions, so the accompanying "the machine tried and failed" note was noise. The model re-added the function three times because nothing told it the actual decision: delete it, or wire it into a caller. Remedies are now selected by lint kind, from a TOML file.

**An advisory ceiling that advised nothing.** The run header proudly printed a 150-line per-write ceiling. The gate logs showed 135+-line lexically unbalanced payloads arriving anyway — the ceiling was a poster, not a gate. It's now enforced at the validation layer with a chunk-first remedy, and every rejected payload is persisted to disk so the gate's decisions are auditable after the fact. While in there, I had the lexer that rejects unbalanced payloads audited adversarially — four thousand lines of brace-dense Rust, format strings, raw strings, the lexer parsing itself. Zero false positives. The rejections were real.

**Feedback that couldn't say which assertion failed.** The longest stall: a probe asserted a missing file must return `Err`. The model returned `Ok(vec![])` — the classic empty-success-on-the-error-path mistake — four rounds running, while the remedy said "align the implementation so all assertions pass." True, and useless. The remedy now names the failing test, quotes the assertion, and states the polarity: the probe expects an error here; you returned success; stop defaulting the error path to empty. The next attempt used `?` and an `Io` error variant. Correct shape, first try, once the feedback said something true.

## The stall that was my fault

The most instructive failure of the week wasn't in the engine at all. A criterion burned twenty-plus rounds across four runs failing one assertion: `rounds == 2`, getting 1. I had amended the spec days earlier saying rounds count *terminal* ledger rows only. The Adversary's ratified probe counted *all* rows. The model read the spec, implemented the spec, and failed the probe — correctly, forever. The contradiction was structurally unfixable from inside the loop, and the loop's job done properly is exactly this: make the contradiction visible instead of letting it produce noise. I amended the spec to match the probe. The criterion converged in two rounds.

Nobody's harness demo includes the part where the operator was the bug. Mine does, because the receipt chain is what caught it.

## What the remedies file accidentally became

Worth naming: three of this week's fixes changed what the factory *says* to its model, and all three landed in a TOML config with a content hash, not in compiled code. The feedback surface of the harness is becoming data — versioned, auditable, reloadable. That's the direction I'd planned for stage three of the self-evolution work (mutable prompts and overlays, compiled core untouched), arriving early and unglamorous through the remedies file. The factory doesn't rewrite its own source yet. It already rewrites its own advice.

## What doesn't work yet

- Milestone one of seven is delivered. Milestone two is mid-flight and slower than target — the model needs several rounds on error-path semantics even with perfect feedback. That looks like a capability floor of a local model, not a harness defect; the harness-adapters direction (a small LoRA trained on this telemetry) is still the answer on the table.
- Parallel criterion execution with receipt arbitration is still not built. It remains the biggest differentiator left.
- Self-evolution is still supervised. Every fix this week was dispatched and re-verified by me. The loop diagnoses; it does not yet prescribe unattended.
- The telemetry has known noise (baseline audits on not-yet-created files pollute the failure-class histogram — which is, fittingly, the exact data the new `stats` subcommand will display).

## The number I care about

Rounds-to-convergence on the hardest criterion: twenty-plus before this week, two after. Not because the model got smarter — because the harness stopped lying to it. That's the whole thesis in one diff: the model is rarely the bottleneck; the description of reality you feed it is.

All receipts, telemetry, and the failure taxonomy remain in the repo. The open list above is accurate as of publication, and the run is still going.
