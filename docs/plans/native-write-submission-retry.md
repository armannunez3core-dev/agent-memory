# Native Write submission retry

## Problem

A native tool reasoner can end its run after looking but before calling submit operations. The
batch then fails as "executor submitted no operations", the write job is marked failed, and its
backlog waits for a later job, even when the conversation held nothing worth keeping. Live Claude
Code traces show this on short conversations: one read, then a final text reply. The text
protocol already gives an unreadable reply one more chance; the native path gives none.

## Contract

- A native run that ends cleanly without an accepted submission is followed by exactly one more
  run of the same reasoner over the same toolkit.
- The second run keeps the instructions, and its material is the batch material followed by a
  closing note: what the first run did, including any refusal, and a request to submit the full
  list, with op skip when nothing is worth keeping.
- The latest accepted submission across both runs is the batch's answer. A batch accepted in the
  first run is never run again.
- If the second run also ends without an accepted submission, the batch fails closed exactly as
  before: nothing is written and the Watermark holds.
- A reasoner failure (timeout, transport, Host error) is not retried here; it propagates as
  before.

## Units

1. Update the Write negotiation design doc with the single submission retry.
2. Add failing unit tests: a skip accepted on the retry, a retry material that carries the first
   run and its refusal, no retry after an accepted first run, a bounded second failure, and no
   retry when the reasoner raises.
3. Implement the retry in the native negotiation, with the closing note owned by the prompts.
4. Run the full suite, Ruff and mypy, then an end-to-end distill through the CLI with a native
   reasoner, before handing off for review.

## Acceptance

- The unit tests above pass; the live refused-submission test asserts that the batch either lands
  an accepted retry or, after exactly two runs, writes nothing and holds the Watermark.
- A traced distill shows two runs only for a batch whose first run submitted nothing.

## Verification

- Before implementation, four of the new unit tests failed with "executor submitted no
  operations"; the no-retry-after-acceptance, reasoner-failure and held-Watermark cases already
  held and now guard the boundary.
- Full suite: 1293 passed, 49 skipped. Ruff and mypy (91 source files) passed.
- Live Claude Code 2.1.272 with `claude-haiku-4-5-20251001`: the five unchanged native Write
  cases passed. The refused-submission case showed all three outcomes across runs — a retry that
  wrote the conversation's fact, a retry that was refused again and held the Watermark, and a
  first run that corrected itself and was not retried — so it now asserts the fail-safe outcome
  instead of one model behaviour.
- CLI: `mem distill` over a small-talk session with the Claude Code host submitted a skip in its
  first run, wrote nothing, and was not retried.
