# HeapBoundaryReceipt 1.0

[配布ZIPをダウンロード](./HeapBoundaryReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review bounded top-k admission and priority-queue changes by record identity, not just by score.** In Python `heapq`, forcing a replacement can evict an existing record even when an arrival is worse for retention; changing the tie-break can preserve all numeric scores while changing which task is processed or retained. HeapBoundaryReceipt replays explicit scenarios using real heapq, shows the affected record IDs, and chooses the smallest permitted operation edits that meet declared observations.

日本語（配布ZIP内: `README.ja.md`） · Sources and validation（配布ZIP内: `VALIDATION.md`） · [MIT](LICENSE)

## Try it

Python 3.10+ intended, CPython 3.12.16 verified. Standard library only. No install, account, network or paid service. Extract the entire ZIP and run from its project directory (on Windows, replace `python3` with `py -3` if needed).

```sh
python3 -B heap_boundary.py plan examples/01-below-boundary-forced-eviction.json --out receipt.json --export replay
python3 -B heap_boundary.py check examples/01-below-boundary-forced-eviction.json receipt.json
python3 -B replay/replay.py replay/recipe.json > actual.json
```

Compare actual.json with replay/trace.json. The replay is standalone and does not import the planner. Output and export names must be new. The walkthrough directory contains this actual generated receipt, replay and result.

Example: capacity two, extraction order low_fifo, initial OldA=5 and OldB=9, arrival New=2. The old `offer_keep` rejects New and keeps OldA/OldB. The candidate `offer_force` evicts OldA and keeps New/OldB. The declared state target selects one edit back to offer_keep. Both admission and extraction order appear in the trace. The 35 synthetic case files and expected outcomes are indexed in examples/index.json.

## Understand ordering and retention

This restricted tool always uses a **min-heap of encoded keys**. Six order modes choose (primary, tie):
- low_fifo: smaller numeric score pops first, then earlier arrival serial.
- low_lifo: smaller score pops first, then later arrival serial.
- low_id: smaller score pops first, then lexicographically smaller ASCII record ID.
- high_fifo/high_lifo/high_id: larger numeric score pops first, with the same respective tie rule.

Initial records get serials in the listed order. Each step's arrival has its own later serial, including steps that never insert it. IDs must be unique across the entire fixture; every comparison key is a strict total order. Reorder re-encodes the live records and heapifies, preserving original serials. No arbitrary payload comparison, dynamic user key function, or equal-comparator ambiguities.

With `pop`, smallest **encoded** key is extracted. With the bounded `offer_keep`, the retained items are the **largest encoded keys**. These are different goals. For low_fifo retention this favors larger scores and, at ties, later arrivals; low_lifo favors earlier arrivals at ties. For high modes retention favors *smaller scores*. Do not read FIFO as "retain earliest arrival" automatically. `offer_strict` and `offer_inclusive` compare only the primary numeric rank at admission, not the tie; when replacement happens, the existing root (including its tie rule) is evicted.

## Input contract

Exactly version (integer 1), steps, fixtures, views, e.g.:

```json
{
  "version":1,
  "steps":[{"old":{"op":"offer_keep","order":"none"},
            "choices":[{"op":"offer_force","order":"none"},{"op":"offer_keep","order":"none"}]}],
  "fixtures":{"Main":{"capacity":2,"order":"low_fifo",
    "initial":[["OldA",5],["OldB",9]],"arrivals":[["New",2]],"probes":["OldA","OldB","New"]}},
  "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"state","target":"old"}]
}
```

- 1–48 steps; each entry has exactly old and choices. Each operation has exactly op and order. 1–5 distinct choices; index 0 is the current candidate. Old is not automatically an allowed choice.
- 1–6 named fixtures; each has capacity (1–16), order (one of the six modes), initial (0–16 record pairs), arrivals (exactly one pair per step), probes (0–64 distinct IDs from initial or arrivals).
- Each pair is [unique ID, integer score] in range -1,000,000 to 1,000,000. No booleans, floats or null scores. IDs (including fixture/view names) start with an ASCII letter and have up to 31 more ASCII letters, digits, underscores or hyphens. Every arrival is reserved even if its operation ignores it. At most 64 records in a complete scenario. Initial size may exceed fixture capacity deliberately for controlled over-capacity behavior.
- UTF-8 JSON only, up to 6,000,000 bytes. Duplicate object keys, unknown keys, duplicate records in a fixture, invalid bounds, and nonfinite values are rejected.

### Operation semantics

All operations have order="none" except reorder, which names a new order. Every step has a fixture arrival even if not consumed by that operation.

| op | behavior |
|---|---|
| push | real heappush, including possible over-capacity |
| pop | real heappop; return extracted record, empty if none |
| peek | return current root without removing; empty if none |
| pushpop | real heappushpop: smaller encoded key removed, possibly the new arrival; empty input rejects arrival |
| replace | real heapreplace: remove existing root and insert arrival; empty input stays empty |
| push_then_pop | actual heappush then heappop |
| pop_then_push | actual heappop then heappush (if empty, no insertion) |
| offer_keep | if under capacity push; if full use heappushpop; if over capacity record over_capacity and do not mutate |
| offer_force | if under capacity push; if full use heapreplace; if over capacity record over_capacity and do not mutate |
| offer_strict | same size guards; if full replace only if arrival primary encoded rank > root primary encoded rank |
| offer_inclusive | same as strict but accept equal primary rank too |
| drain | pop all in encoded order, returning all pairs as records |
| reorder | re-encode current live records and heapify; preserve original serials |
| noop | no change |

`result` has a status: initial, inserted, popped, peeked, evicted, rejected, drained, reordered, noop, empty or over_capacity. Popped/peeked/evicted/rejected include record = [ID, score]; rejected means the incoming record was returned or not admitted. Drained has records = array in extraction order. Empty is the harness's controlled continuation after the native IndexError of pop/replace/peek. This does not imply real application exception handling. A heapreplace and a pop_then_push have equivalent normalized observation on that domain. Raw push/replace primitives need not enforce capacity; over_capacity guards only offer_*.

### Observations

1–60 views with unique id; at least one hard target. Required keys id, fixture, stage, metric, target; stage 0 is initial, stage n is just after step n. Target old preserves the old observation; candidate preserves the choice-zero observation; soft affects only tie-break. For metric probe, present or rank add record (an ID listed in fixture probes). No other extra keys.

| metric | meaning |
|---|---|
| state | entire stage below, including result and probe map |
| order | active mode |
| size/capacity/over_capacity | record count, declared capacity, size>capacity flag |
| root | next record pair or null |
| ordered | logical extraction order as pairs (computed by real pops on a copy) |
| members | lexicographically ordered member IDs |
| scores | numerically ascending multiset of live scores, discards identity |
| result | operation result/status as described above |
| probe | present and zero-based extraction rank for chosen ID; null rank when absent |
| present/rank | only that selected probe field |

Lists are compared with order. Heap array layout is deliberately not a metric: two valid heap representations can have the same logical behavior. Heap invariant is still checked on every actual stage. Rank from a drained copy is not an array index.

A scores-only target can mask differences in retained identities, so request members, ordered, result or a specific probe when the consumer relies on them. The checked receipt includes all traces even if selected views omit these differences.

## Minimum permitted edit and proof scope

The planner executes old and choice-zero contracts on real heapq. For each possible allowed edit vector, it runs the same fixture data and collects actual observations. It tests zero edits first, then completely evaluates the first feasible edit-count depth. Objective: (changed step count, number of declared observations different from current candidate, lexicographic entire choice-index vector). This is minimal within the supplied policies and declared behaviors, not a code-line count or performance optimizer.

--cap is the search evaluation budget, **not** heap capacity. It is 1–10,000 (default 10,000); the initial candidate counts once, old replay does not. If a depth is interrupted before proof is complete, status hold_cap and no selected export, even if a feasible vector already appeared. If all allowed vectors fail, hold_infeasible. Nominal product is not allocated. Each replay is bounded but large plans may take time. A receipt above the JSON byte bound is rejected.

Exit 0 = match/repair, 3 = hold_cap/hold_infeasible, 2 = invalid input, I/O, limit or mismatch. Receipt records runtime, canonical contract digest, old/candidate traces, target observations, evaluation counts, and if complete selected recipe, observations, edits and score. The check command regenerates the entire receipt for the recorded cap and runtime. This verifies reproducibility, not cryptographic authorship. Holds can also be checked. Native profile count includes the old and candidate replay for each fixture.

On success --export creates replay.py, recipe.json, trace.json and observations.json. All output is local; existing files/directories are not overwritten. Never include sensitive real IDs or values in a contract you may share: receipts contain all supplied records. No pending-task connections, file scraping or app modifications.

## Limitations and tests

Restricted integer priority, unique IDs, fixed serial tie-break, one queue per fixture, explicit finite scenarios. No arbitrary Python code, custom comparators, equality-only payloads, lazy cancellation/decrease-key, concurrency, external queue integration, full source rewrite or guarantee for untested inputs. Only CPython 3.12.16 verified. No demand, novelty, or performance claim. Official sources, existing API difference, independent validation and coverage are in VALIDATION.md.

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```
All 35 examples are synthetic; no dependencies required.
