# Tiny checkers engine

A checkers (English draughts, OpenSpiel dialect) engine in one Python file
of 3,971 bytes. `main.py` is a self-unpacking lzma payload: the engine source
is compressed inside it and executed from its own bytes; no other file is
read, imported or executed, and it talks only to the env over HTTP.

## Design

- Bitboard board (32 dark squares), move generation for compulsory captures
  with full multi-jump sequences, crowning ending the move.
- Negamax alpha-beta with a transposition table, killer moves and a history
  table; captures ordered by value taken, then crowning.
- Late-move reductions on quiet moves, and quiescence through forced
  captures, so a leaf is never a position with a capture to make.
- Iterative deepening to a fixed node budget (16,000 nodes a move, first
  iteration unlimited), never a clock: the same position always gets the
  same move, so live and replayed trials match.
- Evaluation: material (man 100, king 300) plus piece-square terms for men
  and kings, plus a trade term that rewards the side ahead as pieces come
  off. A forced mate found by search is resigned at once to save the clock.

## Lifecycle

1. `POST /game {}` serves the game in play.
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

## Grade it locally

From the competition kit directory:

    node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process

## Licence

MIT, see LICENSE. Written from scratch for this competition; no engine code
was copied.
