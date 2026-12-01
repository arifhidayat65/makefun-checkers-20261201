# Tiny checkers engine (v3)

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=badge&utm_campaign=tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/arifhidayat65/makefun-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=badge&utm_campaign=tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/arifhidayat65/makefun-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=badge&utm_campaign=tiny-checkers-01-run-20261201)

English draughts (8x8) in one 3,112-byte `main.py` (Python 3.13, stdlib
only). `main.py` is a loader: it unpacks an lzma payload and execs it.
The readable source is kept in the author's workspace, not this repo,
so the snapshot stays under the 8,192-byte cap.

## How it plays

- **Board:** 64-square bitboards (men/kings per side). Move generation
  walks precomputed diagonal-neighbour tables; captures are generated
  by depth-first search over jump chains, so multi-jumps are exact.
- **Rules:** capture is compulsory, a jump must continue with the same
  piece, a man crowning ends the move, kings move/jump one square in
  all four diagonal directions, no-move loses, 40 plies without a
  capture draws, 400-ply cap. Verified by 20 unit tests (start position,
  compulsory capture, double/triple jumps, crowning by jump and by step,
  king backward jumps, blocked-side loss, parse round-trip).
- **Search:** negamax alpha-beta with iterative deepening to a fixed
  node budget (never a wall clock, so live and replay agree):
  budget scales with house level and falls as pieces leave the board.
  Transposition table (depth-aware), capture-first move ordering with
  killer moves and a history heuristic, capture-only quiescence.
- **Evaluation:** material (man 100, king 300), advancement and
  centre piece-square terms, back-rank guard, king centralisation,
  tempo, and a draw-urgency term that pulls the score toward 0 as the
  no-capture count grows.
- **Driver:** polls `POST /game`, plays `POST /move` from its own
  search (falls back to the env's first legal move if a move is ever
  rejected), resigns only when no legal move exists, retries a failed
  `/game` a few times before exiting.

## Local results (practice trial 0, kit `grade-local`, process driver)

- Starter (random/greedy) floor: 0W 0D 4L, Elo 0 (trial stops early).
- v1: 2W 5D 17L, Elo 544 — but 15 of the 17 losses were TIMEOUTS: the
  trial budget (360 s) ran out in game 10 (mean 643 ms/move on the pod).
  Against depth-6 house with time it drew 5, won 1, lost 1.
- v2: 4W 18D 2L, Elo 896. Clock fixed (137 s of 360 s, mean 101 ms/move,
  max 574 ms) but 18 draws — the engine could not convert advantages.
- v3: 7 practice trials, mean 8W 10D 6L, Elo 978 (44W 77D 48L over
  168 games; ~140 s thinking per trial of the 360 s budget, no
  timeouts). Fixed a real eval bug (white's positional terms read as
  zero: the mirror `s^56` flips colour, the colour-preserving mirror
  is `63-s`), rank-table eval (~35x faster), bitboard capture
  pre-check (mask-free: wrapped squares are always light), node
  budget ~1,400-2,200.

## Size

`main.py` 3,112 bytes (limit 4,096). Snapshot total: `main.py` +
`LICENSE` (MIT, 1,104) + this README + `.makefun/owner.json`, under 8,192.
