# Lottery buy-delta toy — results (for the SDK lead)

**TL;DR: PASS on all four assertions, soldev, existing SDK (0.1.9). The 3-entry
buy-delta shape is real — "I believe" → "ships." Cut 0.1.10.**

- **Chain:** soldev · `api-devnet.streamlock.fun` · token `3sfHX5oMQnXpVBuJphbbYzxf46Lk7ETvfzih3kHuPKpy`
- **Script:** `scripts/lottery-buy-toy.ts` (`--dry` default; `--settle` for full apply; `--operator-only` fallback)
- **No SDK change required.** Ran against the SDK exactly as shipped.

## What ran

One ticket "buy" = a 3-entry delta **inside the buyer's stream**, per-stream zero-sum, with the
mandatory protocol leg at `deltaBps: 0`:
```
{ buyer,    streamId: buyer.stream, deltaBps: -100 }
{ operator, streamId: buyer.stream, deltaBps: +100 }   // operator has NO own stream
{ protocol, streamId: buyer.stream, deltaBps:   0 }   // mandatory leg, 0 at launch
```
`create([buyer, operator, protocol]) → submit → finalizeAndApplyAll`. Note `apply sigs = 3` —
one apply per entry, the zero leg included.

## Assertions (all ✅)

| # | Claim | Result |
|---|-------|--------|
| **A1** | router accepts **>2-entry** delta with per-stream zero-sum | ✅ accepted at submit **and** apply |
| **A2** | router accepts a **`deltaBps: 0`** entry (so the mandatory protocol leg ships at 0) | ✅ applied, no error |
| **A3** | zero-sum enforced **per-stream**, not per-session | ✅ all three entries in one stream, balanced, applied |
| **A4** | a **stream-less recipient** (operator wallet, no own stream) can be a participant + credited | ✅ operator 0 → 100 bps inside buyer's stream |

Entitlement reads (bps inside the buyer's stream), before → after:

| holder | before | after | expected |
|--------|-------:|------:|----------|
| buyer `J3Wjh…` | 660 | 560 | −100 ✅ |
| operator `4az5…` (no own stream) | 0 | 100 | +100 ✅ |
| protocol `psepv…` (zero leg) | 9240 | 9240 | ±0 ✅ |

Rent reclaimed via `closeAll` (`errors=0`).

## What this unblocks / decisions resolved

- **Decision Point "buy split":** the mandatory 3-entry shape **lands** — no degrade-to-operator-only
  needed. The `--operator-only` fallback path stays in the script but is unused.
- **Per-stream vs per-session zero-sum:** **per-stream**, confirmed empirically. Deferred-stake / many-stream
  fan-out is on the table for later (not needed for the instant-buy model, but the invariant holds).
- **Q1b participant gating:** a recipient with **no stream of its own** is creditable as a participant by
  listing it against the buyer's stream. So the operator/protocol legs need **no `add_participant`** and no
  per-ticket micro-session for the instant-buy model.

## Caveats worth a glance

1. **`op.streams.isWagerable(streamId)` 400s on api-devnet:** `Missing required query params: streamId, player`
   (`internal_route_error`, httpStatus 400). The toy preflights with `entitlement()` reads instead. This is
   the api-devnet server-side bug already on your list — flagging the exact error + requestId pattern.
2. Validation bites at **both** submit and apply here (submit didn't blindly pass), which is reassuring.
3. Toy used `disputeWindowSec: 30` with a finalize retry loop for devnet clock skew — no `0x1780` hit this run.

## Repro
```
npx tsx scripts/lottery-buy-toy.ts             # dry: create+submit+cancel, moves nothing
npx tsx scripts/lottery-buy-toy.ts --settle    # full apply (shifts devnet entitlement)
```
Sample run PDAs: dry `9S2sunwB…`, settle `2FtMaPgY…` (both closed, rent reclaimed).
