# Tiny checkers engine (v1)

English draughts (8x8) in one 3,727-byte `main.py` (Python 3.13, stdlib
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
- v1: _to be filled after grading_.

## Size

`main.py` 3,727 bytes (limit 4,096). Snapshot total: `main.py` +
`LICENSE` (MIT, 1,104) + this README, under 8,192.
