# Tiny Checkers Engine

A checkers (8x8 English draughts, OpenSpiel dialect) engine in 4 KB of
Python 3.13, standard library only. Entry for make.fun bounty
`tiny-checkers-01-run-20261201`.

## Design

- 32-square bitboards (`bm`, `bk`, `wm`, `wk` as Python ints)
- Negamax alpha-beta with iterative deepening (depth 2–12) under one
  fixed 10,000-node budget per move — deterministic, no clock, no
  unseeded randomness
- Transposition table, TT/capture/promotion move ordering, capture
  extension at depth 0
- Evaluation: man 100 / king 200, piece-square tables (men advance,
  kings centralise), endgame amplification at 8 pieces or fewer
- Compulsory captures, multi-jumps with the same piece, crowning ends
  the move — move generation verified against the live env (98
  positions, 0 mismatches)

## Files

- `main.py` — the entry (kit-compressed from the readable source)
- `LICENSE` — MIT

## License

MIT — see `LICENSE`.
