# Sharded review execution and publication

## Status

Implemented for issues [#99](https://github.com/dragoscirjan/code-review/issues/99) and [#100](https://github.com/dragoscirjan/code-review/issues/100), following the sharded review work from #80/#93/#97.

This page documents the review execution strategy, the run-log progress channel, the mid-run managed-comment heartbeat, progressive inline publication, and the incremental emission protocol. Review strategy selection is version `REVIEW_STRATEGY_VERSION = 3`; the run-log channel and emission protocol are both version 1.

## Strategy selection and the single-shard guard

`selectReviewStrategy` remains deterministic over the fetched diff. For the `auto` request it computes the escalation reasons exactly as before (`diff-truncated`, `many-files`, `many-changed-lines`, `large-model-diff`, `partial-analyzer-coverage`, `sensitive-surface`). The change from V2 behavior:

- When the escalation reasons select `sharded`, selection now also computes the deterministic shard plan with the same `splitDiffShards` call and caps the executor uses. If that plan yields at most one shard, selection returns `single-pass` and appends the new reason `single-shard-plan`. A sharded plan over one shard only adds shard overhead and turns one malformed response into a fully degraded run, so the plan executes as one single pass.
- Explicitly requested strategies are unchanged: `single-pass` stays forced, and a `specialists` request still executes sharded (one shard plus reject-only merge pass) even when the split yields a single shard.
- The executor applies the same guard as defense in depth: a `sharded` plan for `auto` whose executed diff (possibly a smaller incremental subset) splits into at most one shard runs the single pass and records `singleShardFallback` in the execution summary. The managed comment states this in the analysis report.

Deadline accounting: shards skipped by the aggregate deadline are reported as not covered, and the counter accumulates rather than overwrites, so a partial (malformed-tail) shard stays not covered when a later shard hits the deadline. The execution summary carries the actual `totalShards`, which publication uses for the coverage statement instead of deriving it from two overlapping counters.

## Run-log progress channel

A bounded, versioned host-side logger (`review-progress.ts`, `REVIEW_PROGRESS_VERSION = 1`) emits one line per lifecycle event to the Actions job log:

- `review-started`, `context-planned`, `publication-completed` (from the action entry point);
- `single-pass-started` / `single-pass-completed` (including single-shard fallback execution);
- `shard-queued`, `shard-started`, `shard-completed`, `shard-skipped` (fully malformed or deadline-expired), `shard-partial` (valid increments kept under a malformed tail);
- `merge-pass-started` / `merge-pass-completed` / `merge-pass-skipped`, `review-completed`.

Line shape: `[review-progress v1] +<seconds>s phase=<phase> [shard=<index>/<total>] [findings=<n>] [degraded=true]`.

Constraints:

- Lines carry status words, shard indices, counters, and elapsed time only. They never contain prompts, diff content, model output, or any untrusted pull request content, and every line passes the host secrets scan before it is written.
- Volume is capped at `MAX_PROGRESS_LOG_LINES = 200` lines; events beyond the cap are counted as suppressed, never logged.

## Mid-run managed-comment heartbeat

The managed summary is no longer static while a shard executes:

- Publication registers a shard-start handler. While one shard runs, the managed comment is re-edited on a fixed cadence (`HEARTBEAT_INTERVAL_MS = 60s`) with live elapsed time: `shard N of M running, Xs elapsed`.
- Heartbeat volume is bounded by `MAX_HEARTBEAT_UPDATES = 30` updates per run.
- Every heartbeat write goes through the existing managed-comment lease chain (`upsertManagedComment` with the current lease; the lease digest chains from the previously written body). A failed heartbeat is logged and skipped; it never fails the review, because the final publication still re-asserts freshness before its own writes. The shard-skip handler drains any in-flight heartbeat write before returning, and the executor awaits it, so the next shard's lease freshness check never observes the managed comment mid-edit.
- All progressive writes (heartbeat and shard-completion edits) are serialized through one write queue so the lease chain can never fork. A shard-completion write failure still aborts the review exactly as before.
- The heartbeat starts when a shard starts, stops when that shard completes or is skipped, and always stops before the final authoritative publication.

## Incremental emission protocol (shard prompts, version 1)

The shard prompt appends a fixed, versioned addendum (`SHARD_EMISSION_PROTOCOL_VERSION = 1`): the model may emit findings incrementally, one complete v1 review document per line, at most `MAX_SHARD_EMISSION_LINES = 32` documents, with no other text.

The protocol states the host-side combined cap: findings across all emissions must not exceed `MAX_FINDINGS_PER_SHARD`, so a protocol-compliant response can never trip the per-shard finding limit.

Host parsing (`parseShardReviewOutput`):

- A single complete v1 document is accepted unchanged, so existing single-document outputs behave exactly as before.
- Otherwise the output is parsed line by line under the same strict v1 contract per line. Findings from valid increments accumulate; lines that fail strict parsing are counted as malformed increments instead of discarding earlier valid ones. Blank lines are ignored.
- If every line fails, the whole output is malformed and the shard degrades per #93 as before.

A shard whose tail is malformed is still reported as degraded and not covered, and its valid, validated findings are kept and published. Per-shard and cumulative finding caps (`MAX_FINDINGS_PER_SHARD`, `MAX_RAW_SHARD_FINDINGS`) and the foreign-path check keep their existing fatal semantics. No free-form instructions are accepted through the protocol; the protocol text is fixed and versioned in the source.

## Progressive inline publication

When progressive publication is enabled for a sharded run, per-file inline comments are published on the go:

- After each shard's candidates pass validation, findings are published as provisional per-file review comments (standalone review comments, not a review submission) with the visible marker `Provisional — published while the review is still running; pending merge-pass confirmation.` and a distinct machine-readable trailing marker, `code-review-inline-provisional:<backend>:v1:<fingerprint>`. The provisional marker class is deliberately separate from the final inline marker: history suppression only matches final markers, so a provisional comment abandoned by a failed run can never silently suppress the finding on a later run.
- At the start of every progressive run, publication sweeps and deletes any actor-owned provisional-marker comment left behind by an earlier failed run, before publishing anything new.
- Caps and dedup are enforced across the whole run, not per shard, through a per-run registry keyed by anchor. A finding is skipped when its fingerprint was already published this run or its anchor is already provisionally covered. The run-wide inline cap is never exceeded: provisional publications consume cap budget, and the final batch selection is sliced by the remaining budget.
- After the merge pass, publication reconciles the registry against the final accepted findings:
  - a confirmed finding keeps its comment: ownership is verified against the provisional marker the comment was created with, and the body is rewritten with the final inline marker, so the comment becomes ordinary history;
  - a finding rejected, deduplicated by the merge pass, memory-suppressed, or beyond the run-wide cap has its comment deleted;
  - a legacy migration that suppresses inline publication deletes every provisional comment.
- Every update and delete first performs the ownership check: the comment must belong to the expected actor and its final line must be the expected fingerprint marker. A failed ownership check fails publication closed.
- History suppression treats fingerprints published provisionally during this run as this run's publications, not history, so counts (`inlineSelected`, `inlineHistorySuppressed`, `inlineLimitOmitted`) stay consistent and no confirmed finding is re-created in the final inline batch.

Publication of provisional comments never bypasses existing checks: each body passes the host secrets scan before any write, and findings were already validated against the authoritative diff.

## Publication cap defaults and operator pitfalls

Per-file inline publication is enabled by default: `max-inline-comments` defaults to `10` (GitHub limit is `0` through `10`), and `0` is the explicit summary-only opt-out. The managed summary's analysis report always shows the effective cap (`Inline comment cap: N`), so a `0` misconfiguration is visible in the published artifact itself, not only in the job log.

Operator note on re-runs: GitHub re-runs of an old workflow run reuse the workflow definition (and its action inputs) from the original triggering event. Editing action inputs on `main` therefore only affects freshly triggered runs (a new push, close/reopen, or a new PR event), never re-runs of an older run object. An undeclared `with:` key (for example a misspelled input name) is silently dropped by the runner; the effective inputs are always visible in the job log's `with:` block of the run that actually executed.

## Security boundaries

- The progress channel and heartbeat content are fixed status wording plus numbers; they cannot carry untrusted PR content or secrets.
- The incremental emission protocol is untrusted model output parsed strictly per increment; invalid increments are skipped, never interpreted as instructions.
- Provisional inline comments and their reconciliation use the same ownership rules (marker plus expected author) as all managed publication, and least-privilege `pull_requests: write` PAT permissions suffice for the new standalone create/update/delete calls.
