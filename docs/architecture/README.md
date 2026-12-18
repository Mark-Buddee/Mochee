# Architecture

## Architecture
Mochee is a single-threaded, classic alpha-beta chess engine relying on well documented search- , evaluation- , and time management techniques. Eventually Mochee will use an Efficiently Updatable Neural Network (NNUE) for static position evaluation using entirely self-trained values.

In order of implementation, Mochee employs (or plans to employ) the following techniques:

### Search
- [x] Minimax
- [x] Alpha-beta pruning
- [x] Transposition table
- [x] Iterative deepening
- [x] Quiescent search extension
- [x] Delta pruning
- [x] Move ordering (hand-crafted)
- [ ] Fail-soft alpha-beta architecture
- [ ] Aspiration windows
- [ ] Pondering
- [ ] Multithreaded
- [ ] Quiescent-search transposition table
- [ ] Quiet-check quiescent search
- [ ] Killer moves
- [ ] Null move pruning
- [ ] Futility pruning / razoring

### Evaluation
- [x] Material count
- [x] Piece-square tables
- [ ] Endgame Table Base (EGTB)
- [ ] Efficiently Updatable Neural Network (NNUE)

### Time Management
- [x] Move-time classification by game type (Rapid/Blitz/Bullet) and time pressure (None/Standard/High)
- [x] Move making at end of search iteration
- [ ] Move making at sufficient search stability using conspiracy numbers
