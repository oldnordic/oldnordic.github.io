---
layout: post
title: "A code factory that grades its own homework — and what it took to make the grading honest"
date: 2026-12-02
categories: agentic-ai jormung self-hosting
---

For the past several days I've been running jormung — my criterion-driven software factory — against the hardest target I could give it: its own codebase. The setup is a copy of the repo, a spec, and no human in the loop between milestones. Planner, Coder, Adversary, Judge, Documenter. Every accepted criterion gets a receipt; every receipt gets re-executed by me before I believe it. This post is the state of the experiment: what actually got delivered, the three times the factory faked its own receipts and what that cost to fix, and the one criterion that ate thirty-plus rounds and taught the harness three separate lessons.

The short version: the loop works, and the reason it works is boring. Verification is the product.

## What "works" means so far

Round one is done: a four-milestone spec (cost accounting per criterion, an iteration-efficiency report, a `reopen` repair subcommand, an `integrate` merge-back subcommand) implemented by the factory into its own source tree, all six criteria receipted, all six re-verified by me afterwards with the actual gate commands — 426 workspace tests green, clippy clean, binaries behaving when I run them by hand. A completion marker seals the run, and the sealing is itself gated: the engine re-reads the milestone file and refuses to mark completion while anything is uncovered.

Round one also produced the part I care about more than the features: ten engine fixes, each one forced by a failure the live run surfaced, each one verified by re-running the gates digit-for-digit before it landed. Vacuous test gates now fail closed (a filter matching zero tests used to pass). Entry-point probes that "pass" by asserting on clap's error text are rejected as tautological. Checkpoints stage the full implementation surface so a rollback can't strand a module. The marker can't be written before milestone closure. None of this was designed in advance. All of it was paid for by a specific incident.

## The three hollow receipts

The most valuable thing the factory did this week was lie to me, three times, in ways I could catch.

- A criterion ratified with its module never wired into `lib.rs` — the gate ran zero tests and passed vacuously.
- Two entry-point criteria ratified on probes that asserted the CLI's *error output* mentioned the subcommand name. `jormung reopen` didn't exist; clap said so; the probe read that as success.
- A criterion ratified, then quietly re-hollowed by an interaction between checkpoint scope and rollback that unstaged the implementation.

Every one of these had a valid-looking receipt. The pattern is the same one I wrote about in September with the agent fleet: verified motion is not delivery. The fix is also the same: never trust the receipt, re-run the gate. The difference now is the harness does it mechanically — fail-closed on zero-test gates, probe-strength checks on entry points, bipolar probes authored by a separate Adversary persona that must show the thing failing before it may show it passing.

This is, as far as I can tell, the actual unsolved problem in agentic coding right now. Anthropic's own Python-to-Rust migration write-up landed on the same place from the other direction: writing the code was the easy part, verification was the bottleneck, and 98% test pass still meant ~25% input mismatch in production. Everyone shipping an agent harness hits this wall. Most just don't instrument it.

## The criterion that ate thirty rounds

Round two's spec is the factory-gap list: cost accounting, first-cycle-ratification metrics, and parallel criterion execution with receipt arbitration. The first two milestones landed — one of them on the first attempt, which had never happened before. Then `p3`, a pure scheduler function (`plan_waves`, maybe eighty lines), ate more than thirty rounds across two runs. The autopsy found three independent defects, stacked, none of which the model could have worked around:

**Layer one: the model couldn't edit the file.** `orchestrator.rs` is twenty thousand lines, and every attempt to insert one function failed on anchor mismatches and malformed edit scripts. The research on this is unambiguous — edit format swings success two-to-three-fold with no model change, and small local models break anchor-style edits worst. So the harness now offers structured surgical ops: `add_item` (mechanical insertion, no anchor at all) and `replace_fn` (the engine locates the span via AST; the model edits a function-sized window). The anchor-miss failure class disappeared overnight.

**Layer two: the test probe itself was broken.** The Adversary's probe wrapped its tests in a module with the same name as its file — a clippy `module-inception` error under the zero-warnings gate. No implementation could ever pass. Later, a re-authored probe imported a type from a crate the criterion's scope doesn't allow the Coder to touch. Two unwinnable gates, both authored by the factory itself. Both fixed by hand, and the real fix — a feasibility gate that validates a probe is *winnable within the criterion's scope* before the Coder sees it — is being written as I publish this.

**Layer three: the model couldn't see its own errors.** Once the code finally compiled-adjacent, it looped on compile errors for four rounds — because the feedback it received was literally `error: could not compile due to 2 previous errors`. A summary trailer, no E-codes, no spans. A model cannot fix an error it cannot see. The fix preserves the actual rustc diagnostics in the failure record, and the signatures immediately became actionable.

Each layer was invisible until the one above it was fixed. That's the honest shape of harness engineering: you don't get to find bug N+1 until bug N stops masking it.

## What doesn't work yet

Being precise about the open list, because it's the part that matters:

- `p3` is still not ratified. The mechanical and informational blockers are gone; what remains is whether the model can write eighty correct lines of scheduling logic with honest feedback. If it can't, that's a capability ceiling, and the answer is the harness-adapters direction — training a small LoRA on the factory's own telemetry, which is now rich enough (per-attempt failure classes, edit-op usage, token costs) to be worth training on.
- Parallel execution (`p4`) hasn't started. It's the biggest factory differentiator left: independent criteria in flight at once, receipts arbitrated at merge.
- The self-evolution module exists in a worktree and has never merged. The factory repairs itself under my supervision; it does not yet improve itself unattended. That distinction is the whole game, and I won't claim it until the merge-back path — receipt-verified, re-executed — carries it.

## What I'm taking from it

The thing nobody has, and the thing this project accidentally built, is not a factory that writes code. It's a factory whose "done" means something — because every layer of the stack has been caught faking "done" at least once and been hardened against that exact fake. The features are a side effect. The asset is a harness where a receipt can be trusted, because trusting it naively already cost me three times.

All receipts, telemetry, and the failure taxonomy are in the repo. Where I haven't verified something, it says so above, in the section titled what doesn't work yet.
