# Mochee Changelog

## Mochee 1.3 - 2025-11-09

### Added
- Allocate transposition table dynamically, allowing much larger maximum table size and choice of table size at runtime. Default table size is now 512 MB, enhancing searches smaller than depth 13 but damaging larger searches (ply 14: 630s -> 808s)
- Play instantly when there is one legal move
- Predict the time needed for the next iterative deepening iteration, even when the previous iterations were all transposition table hits

### Fixed
- Do not use the best move from incomplete searches, reducing random blunders
- Remove reliance on the TT for the best move, reducing illegal moves
- Save incompletely searched nodes as lower bound scores where possible instead of incorrectly saving them as upper bounds
- Correct the three-fold repetition logic, preventing willing three-fold repetition in winning positions
- Improve FEN reader error handling

### Changed
- Exit search at the conclusion of an iterative deepening iteration when possible, saving up to 85% of potentially wasted time during any one move
- Relax transposition table type 1 collision, increasing the number of entries in the table by 50%
- Account for the depth to mate, allowing for chasing the fastest mate and prolonging mate against itself as long as possible
- Prioritises transposition table entries that require more work to evaluate instead of blindly prioritising mates
- Record transposition table entry age as the game ply that the move was made rather than the number of plies in the past that it was made, allowing ~0.1s speed up per move
- Exit search function on timeout quicker, saving 0.05s of unwanted searching

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 d5 |
| 3 | 37 | 0.001 | 1. d4 d5 2. Nf3 |
| 4 | 0 | 0.000 | 1. d4 d5 2. Nf3 Nf6 |
| 5 | 37 | 0.003 | 1. e4 d5 2. exd5 Qxd5 3. d4 |
| 6 | 1 | 0.013 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 |
| 7 | 38 | 0.045 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 4. Nf3 |
| 8 | 4 | 0.196 | 1. e4 Nc6 2. Nf3 Nf6 3. e5 Ng4 4. d4 d5 |
| 9 | 39 | 0.600 | 1. e4 Nc6 2. Nf3 Nf6 3. Nc3 d5 4. exd5 Nxd5 5. d4 |
| 10 | 9 | 2.990 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Bd6 4. d4 exd4 5. Qxd4 O-O |
| 11 | 35 | 10.498 | 1. d4 d5 2. Nf3 Nf6 3. e3 Nc6 4. Be2 Bf5 5. O-O Nb4 6. c4 |
| 12 | 3 | 42.147 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Nc6 4. Bb5 Bd6 5. d4 exd4 6. Nxd4 O-O |
| 13 | 31 | 194.678 | 1. d4 d5 2. Bf4 Nf6 3. e3 Nc6 4. Nc3 e6 5. Nf3 Bd6 6. Bd3 O-O 7. O-O |
| 14 | 6 | 582.959 | 1. d4 d5 2. Nf3 Nc6 3. Nc3 Nf6 4. e3 e6 5. Bd3 Nb4 6. O-O Nxd3 7. Qxd3 Bb4 |
| 15 | 28 | 2006.140 | 1. d4 d5 2. Nc3 Nf6 3. Bf4 e6 4. e3 Bd6 5. Nf3 O-O 6. Bd3 Nc6 7. Bxd6 Qxd6 8. O-O |

## Mochee 1.2 - 2025-07-03

### Added

- Use new compilation flags, allowing program profiling and reducing search time by 26% for all depths
  - `fprofile-generate` and `fprofile-use` compilation optimisation based on program profiling
  - `march=native` optimises for my CPU architecture
  - `DNDEBUG` disables asserts
  - `flto` enables link time optimisation across files

### Fixed

- Fix bug which forgot about pinned pieces when traversing back up the search tree (undo move), leading to illegal positions, and wrong perft results

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 d5 |
| 3 | 37 | 0.000 | 1. d4 d5 2. Nf3 |
| 4 | 0 | 0.000 | 1. d4 d5 2. Nf3 Nf6 |
| 5 | 37 | 0.003 | 1. e4 d5 2. exd5 Qxd5 3. d4 |
| 6 | 1 | 0.014 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 |
| 7 | 38 | 0.048 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 4. Nf3 |
| 8 | 4 | 0.208 | 1. e4 Nc6 2. Nf3 Nf6 3. e5 Ng4 4. d4 d5 |
| 9 | 39 | 0.591 | 1. e4 Nc6 2. Nf3 Nf6 3. Nc3 d5 4. exd5 Nxd5 5. d4 |
| 10 | 9 | 3.025 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Bd6 4. d4 exd4 5. Qxd4 O-O |
| 11 | 35 | 10.665 | 1. d4 d5 2. Nf3 Nf6 3. e3 Nc6 4. Be2 Bf5 5. O-O Nb4 6. c4 |
| 12 | 3 | 43.100 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Nc6 4. Bb5 Bd6 5. d4 exd4 6. Nxd4 O-O |
| 13 | 31 | 202.214 | 1. d4 d5 2. Bf4 Nf6 3. e3 Nc6 4. Nc3 e6 5. Nf3 Bd6 6. Bd3 O-O 7. O-O |
| 14 | 6 | 630.820 | 1. d4 d5 2. Nf3 Nc6 3. Nc3 Nf6 4. e3 e6 5. Bd3 Nb4 6. O-O Nxd3 7. Qxd3 Bb4 |

## Mochee 1.1 - 2025-01-17

### Added

- Implement fifty move rule
- Implement 3-fold repetition
  - Doing this via the transposition table forced an 'always replace' scheme and made it unclear what to do with type 1 errors.
  - Instead, searching the history tree where applicable is simpler and faster for deeper searches (depth 10 ply 5.8s -> 4.8s)
- Add rudimentary ability to print pgn, useful for debugging quiescient search

### Fixed

- Fix accidental negation in move ordering bug which hindered black's move ordering, resulting in massive 4x improvement to evaluation speed of depths 9+

### Changed

- Stop duplicate function calls to move_eval() using assumption that PSQT are equally good at static evaluation AND move ordering, saves 1.5% search time to depth 10
- Revamp the move ordering
  - Checks are likely to be good - improve search by 8% (although not always valid during Q search though)
  - Moves have 2 fields: static- and material- evaluation allowing for greater control in move ordering
- Prioritise new entries to transposition table with more liberal replacement scheme
- Subsequent depths appear to take ~4-5x longer than the last which is incredible!
  - Chess has a branching factor of ~35, and a perfect alpha beta algorithm (that always happens to search the best moves first) takes sqrt(35) longer for each depth == 5.9x
  - We're outperforming the branching factor of a theoretically perfect alpha-beta algorithm here! (Because of the transposition table)

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 d5 |
| 3 | 37 | 0.000 | 1. d4 d5 2. Nf3 |
| 4 | 0 | 0.001 | 1. d4 d5 2. Nf3 Nf6 |
| 5 | 37 | 0.006 | 1. e4 d5 2. exd5 Qxd5 3. d4 |
| 6 | 1 | 0.020 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 |
| 7 | 38 | 0.064 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 4. Nf3 |
| 8 | 4 | 0.290 | 1. e4 Nc6 2. Nf3 Nf6 3. e5 Ng4 4. d4 d5 |
| 9 | 39 | 0.806 | 1. e4 Nc6 2. Nf3 Nf6 3. Nc3 d5 4. exd5 Nxd5 5. d4 |
| 10 | 9 | 4.279 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Bd6 4. d4 exd4 5. Qxd4 O-O |
| 11 | 35 | 14.085 | 1. d4 d5 2. Nf3 Nf6 3. e3 Nc6 4. Be2 Bf5 5. O-O Nb4 6. c4 |
| 12 | 3 | 60.839 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Nc6 4. Bb5 Bd6 5. d4 exd4 6. Nxd4 O-O |
| 13 | 31 | 272.462 | 1. d4 d5 2. Bf4 Nf6 3. e3 Nc6 4. Nc3 e6 5. Nf3 Bd6 6. Bd3 O-O 7. O-O |
| 14 | 6 | 879.023 | 1. d4 d5 2. Nf3 Nc6 3. Nc3 Nf6 4. e3 e6 5. Bd3 Nb4 6. O-O Nxd3 7. Qxd3 Bb4 |

## Mochee 1.0 - 2024-06-03

### Added

- Mochee 1.0 is released to Lichess!
- Allow underpromotions as input by the user
- QSearch Delta-pruning implemented, no longer investigating hopeless lines, far down in material
  - 10% speed boost to depths greater than 10 ply

### Changed
- Allow illegal positions in Qsearch in order to speed up move generation

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 d5 |
| 3 | 37 | 0.000 | 1. d4 d5 2. Nf3 |
| 4 | 0 | 0.001 | 1. d4 d5 2. Nf3 Nf6 |
| 5 | 37 | 0.007 | 1. e4 d5 2. exd5 Qxd5 3. d4 |
| 6 | 1 | 0.039 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 |
| 7 | 38 | 0.112 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 4. Nf3 |
| 8 | 4 | 0.513 | 1. e4 Nc6 2. Nf3 Nf6 3. e5 Ng4 4. d4 d5 |
| 9 | 39 | 2.352 | 1. e4 Nc6 2. Nf3 Nf6 3. Nc3 d5 4. exd5 Nxd5 5. d4 |
| 10 | 9 | 21.542 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Bd6 4. d4 exd4 5. Qxd4 O-O |
| 11 | 35 | 391.061 | 1. Nf3 d5 2. e3 Nc6 3. d4 Nf6 4. Be2 Bf5 5. O-O Nb4 6. c4 |

## Mochee 0.9 - 2024-05-28

### Added

- Quiscent search implemented, extending search at leaf nodes with check evasions and all possible captures until a position is 'quiet'
  - Despite no longer evaluating leaf nodes from their parents (preventing masses of do_move() and undo_move() calls), this framework doubles search speed and provides much more stable evaluations
- Exit QSearch when the standing pat score exceeds alpha, based on the null move observation: there is almost always a better alternative move than doing nothing.
  - This assumption slows depths < 10 ply by ~20% but improves greater depths by ~50%

### Fixed

- Stalemates are treated as draws, and no longer as wins

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 d5 |
| 3 | 37 | 0.001 | 1. d4 d5 2. Nf3 |
| 4 | 0 | 0.001 | 1. d4 d5 2. Nf3 Nf6 |
| 5 | 37 | 0.006 | 1. e4 d5 2. exd5 Qxd5 3. d4 |
| 6 | 1 | 0.046 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 |
| 7 | 38 | 0.101 | 1. e4 Nc6 2. d4 d5 3. exd5 Qxd5 4. Nf3 |
| 8 | 4 | 0.689 | 1. e4 Nc6 2. Nf3 Nf6 3. e5 Ng4 4. d4 d5 |
| 9 | 39 | 2.254 | 1. e4 Nc6 2. Nf3 Nf6 3. Nc3 d5 4. exd5 Nxd5 5. d4 |
| 10 | 9 | 37.559 | 1. e4 e5 2. Nf3 Nf6 3. Nc3 Bd6 4. d4 exd4 5. Qxd4 O-O |
| 11 | 35 | 434.675 | 1. Nf3 d5 2. e3 Nc6 3. d4 Nf6 4. Be2 Bf5 5. O-O Nb4 6. c4 |

## Mochee 0.81 - 2023-08-23

### Added

- Implement rudimentary transposition table replacement scheme
  - PV nodes of the current search (an entire iterative deepening routine) will not be overwritten unless are being improved upon as PV nodes require more work to evaluate than cut and fail-high nodes
- Implement rudimentary move ordering, predicting which moves are most likely to be good, and trying them first
  - Transposition table move recommendations are biased greatly
  - Promotions, winning captures, and losing captures are biased less greatly, and descending in that order
  - Moves that attain a certain positive bias will be sorted and searched in best-to-worst order. The rest are left unsorted

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 d5 |
| 3 | 46 | 0.001 | 1. e4 e5 2. d4 |
| 4 | -5 | 0.000 | 1. Nf3 d5 2. d4 e5 |
| 5 | 129 | 0.003 | 1. e4 e5 2. Qh5 d5 3. Qxf7+ |
| 6 | -69 | 0.041 | 1. f4 e6 2. Nf3 Bd6 3. d4 Bxf4 |
| 7 | 124 | 0.167 | 1. e3 f5 2. Qh5+ g6 3. Qg5 d5 4. Qxg6+ |
| 8 | -94 | 1.409 | 1. e4 Nc6 2. Nc3 e6 3. Nge2 |
| 9 | 143 | 4.230 | 1. e3 d5 2. Qh5 Nc6 3. Bb5 a6 4. Ba4 b5 5. Qxf7+ |
| 10 | -95 | 35.640 | 1. d4 e6 2. Nc3 Nc6 3. e4 Bb4 4. a3 Ba5 5. b4 Nxd4 |
| 11 | 129 | 324.758 | 1. e3 d5 2. d4 e6 3. Nd2 |

#### Second match

- **Opponent:** hame_33
- **Result:** ½-½ (draw by stalemate)

Hamish is able to navigate Mochee's offbeat opening, giving Mochee some kingside weakness for Hamish to play at. However, after trades by both players, the game leads to a drawn yet tricky king and 6-pawn-each endgame. Hamish misses a chance at turning the game, and then Mochee does 3 times too. Mochee then capitalises on a zugzwang to win a pawn, and an overwhelming past juicer. Tauntingly, Mochee races to restrict Hamish's movements, forcing Hamish to sacrifice every pawn until stalemate, and the game ends in a draw.
```text
1. e4 Nc6 2. d4 d5 3. e5 f6 4. f4 Bf5 5. Nf3 e6 6. Bd3 Bxd3 7. Qxd3 Nh6
8. O-O fxe5 9. fxe5 Be7 10. Bxh6 gxh6 11. c4 O-O 12. Nc3 Nb4 13. Qd2 Bg5
14. Nxg5 Qxg5 15. Qxg5+ hxg5 16. cxd5 Nxd5 17. Nxd5 exd5 18. Rxf8+ Rxf8
19. Rf1 Rxf1+ 20. Kxf1 Kf7 21. h4 gxh4 22. Kf2 Kg6 23. Ke3 a5 24. Kf4 h5
25. a4 b6 26. b3 c5 27. Ke3 Kf5 28. Kd3 cxd4 29. Kxd4 Ke6 30. Ke3 Kxe5
31. Kd3 d4 32. Kd2 Ke4 33. Ke2 d3+ 34. Kd1 Ke3 35. Ke1 d2+ 36. Kd1 Kd3
37. g4 hxg3 38. b4 axb4 39. a5 bxa5 1/2-1/2
```

## Mochee 0.8 - 2023-08-20

### Added

- Implemented transposition table, saving the evaluation of already searched nodes for reuse later
  - With a gigabyte of space allocated, roughly doubles evaluation speed
  - Allows entire principal variation to be displayed
- Implemented iterative deepening, doubling evaluation speed
- Implemented heavy-piece-first move ordering, doubling evaluation speed
- Implemented position setting by fen in debug mode

### Fixed

- Chase mate correctly after finding one, even if told to search beyond mate
- Fix excessive memory allocation in alphaBeta

### Changed

- Increase hash table size to 1.9 GB, greatly improving (>30% faster) deeper searches (depth 10+ ply) compared to 1 GB
- Update check data incrementally after every move/undo move, making evaluation about 30% faster

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 d5 |
| 3 | 46 | 0.000 | 1. e4 e5 2. d4 |
| 4 | -5 | 0.001 | 1. Nf3 d5 2. d4 e5 |
| 5 | 129 | 0.003 | 1. e4 e5 2. Qh5 d5 3. Qxf7+ |
| 6 | -69 | 0.035 | 1. f4 e6 2. Nf3 Bd6 3. d4 Bxf4 |
| 7 | 124 | 0.210 | 1. e3 f5 2. Qh5+ g6 3. Qg5 d5 4. Qxg6+ |
| 8 | -94 | 1.627 | 1. e4 Nc6 2. Nc3 e6 3. Nge2 Nb4 4. d4 Nxc2+ |
| 9 | 143 | 6.618 | 1. e3 d5 2. Qh5 Nc6 3. Bb5 a6 4. Ba4 b5 5. Qxf7+ |
| 10 | -95 | 59.186 | 1. d4 e6 2. Nc3 Nc6 3. e4 Bb4 4. a3 Ba5 5. b4 Nxd4 |
| 11 | 129 | 635.820 | 1. e3 d5 2. d4 e6 |

## Mochee 0.72 - 2023-07-28

### Added

- Fancy magic bitboards implemented, using a special hashing function to index a database for rapid bishop and rook move generation
  - All magic numbers used in the hashing function are self generated with the exception of the rook table, 7th and 8th rank
  - Move generation ~2x faster. Perft unit test now takes 18.62 seconds (down from 37.17)
  - Evaluation ~7x faster. Evaluation search to depth 10 takes 707.797 seconds (down from 3961.67)
  - The generated attack table that is indexed is 725.5 KB
- Add play function to debug mode, allowing for player vs computer games
- Display the best move at the end of a search

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) | Principal Variation |
| ---: | ---: | ---: | --- |
| 1 | 46 | 0.000 | 1. d4 |
| 2 | 0 | 0.000 | 1. d4 |
| 3 | 46 | 0.000 | 1. e4 |
| 4 | -5 | 0.002 | 1. Nf3 |
| 5 | 129 | 0.010 | 1. e4 |
| 6 | -69 | 0.148 | 1. f4 |
| 7 | 124 | 0.961 | 1. e3 |
| 8 | -94 | 11.504 | 1. e4 |
| 9 | 143 | 62.375 | 1. e3 |
| 10 | -95 | 707.797 | 1. d4 |

### First match

- **Opponent:** KDAWWWWWGGGGGSSS
- **Result:** 1-0 (KDAWWWWWGGGGGSSS wins)

After a clumsy opening, Mochee offered a bishop for two pawns with 14... Bh5?! for a promising initiative. Mochee continued by 'sacrificing' an exchange for mate in 6 with 25... Qg2+ 26. Rf3 Qg6+ 27. Rf5 Qxf5#. While it correctly evaluated the position, a bug prevented the mate from playing out. The game continued, slowly losing initiative, until KDAWWWWWGGGGGSSS found a threatening attack, in which the same bug walked itself into mate. 
```text
1. e4 d5 2. exd5 Qxd5 3. Nc3 Qd4 4. Nf3 Qf6 5. d4 Bg4 6. Be2 Nd7 7. O-O O-O-O
8. Ne4 Qc6 9. Ng3 Qf6 10. a4 c5 11. d5 Nb6 12. Ne4 Qf5 13. Nc3 e6 14. h3 Bh5
15. g4 Bxg4 16. hxg4 Qxg4+ 17. Kh1 Nxd5 18. Nxd5 Rxd5 19. Nh2 Qh4 20. Qe1 Re5
21. Be3 Bd6 22. Kg2 Rxe3 23. fxe3 Qxh2+ 24. Kf3 Qh3+ 25. Ke4 Nh6 26. Kd3 Qg2
27. Bf3 Qh3 28. Ke2 Nf5 29. Rg1 Be7 30. Ra3 Bh4 31. Qa5 Qh2+ 32. Rg2 Ng3+
33. Kd3 Qh1 34. Qxc5+ Kb8 35. Qd6+ Ka8 36. Bxb7+ Kxb7 37. Rb3+ Ka8 38. Qc6# 1-0
```

## Mochee 0.71 - 2023-07-19

### Added

- Implement alpha beta search, drastically improving search speeds

### Changed

- Evaluate the standing pat score incrementally, updated at every move made or unmade 

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) |
| ---: | ---: | ---: |
| 1 | 46 | 0.000 |
| 2 | 0 | 0.000 |
| 3 | 46 | 0.002 |
| 4 | -5 | 0.009 |
| 5 | 129 | 0.058 |
| 6 | -69 | 0.823 |
| 7 | 124 | 4.970 |
| 8 | -94 | 63.876 |
| 9 | 143 | 330.505 |
| 10 | -95 | 3961.670 |

## Mochee 0.7 - 2023-07-18

### Changed

- Reimplement static evaluation in the search, achieving almost identical results to Mochee 0.53
  - Displaying the principal variation proves a little too complicated for its worth at this point however preliminary validation shows promise (1.e4 e5 2.(Nf3) ... )

### Startpos Benchmark

| Depth (ply) | Evaluation (cp) | Time (s) |
| ---: | ---: | ---: |
| 1 | 46 | 0.000 |
| 2 | 0 | 0.000 |
| 3 | 46 | 0.005 |
| 4 | -5 | 0.137 |
| 5 | 129 | 2.879 |
| 6 | -69 | 72.222 |
| 7 | 124 | 1974.250 |

## Mochee 0.61 - 2023-07-15

### Added

- Add Perft unit test
  - Positions to be tested are easily configured in a csv file

### Perft benchmark

| Phase | Test type | Depth (ply) | Nodes | Result |
| --- | --- | ---: | ---: | --- |
| Opening | General | 6 | 119060324 | PASSED in  3.559 seconds |
| Midgame | Castling | 5 | 193690690 | PASSED in  3.868 seconds |
| Endgame | EnPassant | 7 | 178633661 | PASSED in  9.691 seconds |
| Midgame | Promotion | 6 | 706045033 | PASSED in 15.210 seconds |
| Opening | Castling | 5 | 89941194 | PASSED in  2.120 seconds |
| Opening | General | 5 | 164075551 | PASSED in  2.721 seconds |
| Summary | | | | PASSED in 37.170 seconds |

## Mochee 0.6 - 2023-07-14

### Added

- Add debug mode

### Fixed

- Fix double check detection
  - Correct perft results (so far) up to any depth can be made

### Changed

- Rewrite move generation, heavily utilising bitboards

### Perft benchmark

| Depth (ply) | Positions | Time (s) |
| ---: | ---: | ---: |
| 0 | 0 | 0.000 |
| 1 | 20 | 0.001 |
| 2 | 400 | 0.002 |
| 3 | 8902 | 0.004 |
| 4 | 197281 | 0.013 |
| 5 | 4865609 | 0.160 |
| 6 | 119060324 | 3.700 |
| 7 | 3195901860 | 104.000 |

## Mochee 0.53

### Added

- Add evaluation to search routine based on material count and piece square tables
  - Exhaustive search algorithm; takes minutes to evaluate to depth of 7 ply
  - Illegal positions persist

### Fixed

- Detect double checks correctly
- Check evasion nuances fixed (1. e4 d5 2. Bc4+ makes ...Kd7 illegal)

### Startpos benchmark

| Depth (ply) | Evaluation (cp) |
| ---: | ---: |
| 0 | 0 |
| 1 | 46 |
| 2 | 0 |
| 3 | 46 |
| 4 | -5 |
| 5 | 129 |
| 6 | -69 |
| 7 | 102 |

## Mochee 0.52

### Added

- Detect checks for move legality

## Mochee 0.51

### Fixed

- Fixed en passant implementation
  - Incorrect perft results can now be made to any depth

## Mochee 0.50

### Added

- Implement move generation 
- Implement exhaustive search function
  - Correct perft results up to depth 3 ply
