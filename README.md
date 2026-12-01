# tiny-checkers-01

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/aip8ai/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/aip8ai/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An 8x8 English draughts engine in 4 KB of Python, written for the
[make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)
tiny-checkers-01 competition. `main.py` is the whole engine: a readable
`engine.py` packed with the kit's `compress` (lzma), 3351 bytes.

## Measured strength

`grade-local` on practice trials (house ladder, real schedule):

- trial-0: Elo 1085 (3 wins, 18 draws, 3 losses)
- trial-1: Elo 1043 (2 wins, 16 draws, 6 losses)
- mean Elo 1064 over the two trials

For comparison, the first version of this engine rated 975 on trial-0.
The house baseline (checkers-lite, depth 7) is estimated around 1150,
so this entry is competitive but not yet above it: it draws the
depth-6 level and beats depth-4, and loses more than it wins against
nodes-32k. Reported as measured, not as a win claim.

## How it plays

- Alpha-beta search with iterative deepening and a transposition table,
  killer moves and a history table for move ordering.
- Quiescence: the search runs on through every forced capture, so a leaf
  is never a position with a capture to make.
- Evaluation: material (man 100, king 175), a piece-square table that
  pays men to advance and kings to centralise, a bonus for keeping the
  back rank, and mobility.
- A fixed node budget per move (30,000 nodes), never a clock: the same
  position always gets the same move, so a trial replays identically,
  and the whole trial stays inside the 360 s clock.

## The rules it plays by

English draughts as OpenSpiel plays it: black first, men step and jump
diagonally forward, kings one square in any diagonal direction, captures
compulsory with multi-jumps, crowning ends the move, no move loses,
40 plies without a capture draws, 400 plies draws.

## Grade it

    node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --worktree --instances 1

## Files

- `main.py` — the engine (packed, 3169 bytes)
- `engine.py` — the readable source (kept beside the entry, not committed)
- `LICENSE` — MIT
