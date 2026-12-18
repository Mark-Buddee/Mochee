
# Mochee - <u>Mo</u>ther of <u>Che</u>ss <u>E</u>ngines

Mochee ( MO-chee ) is a UCI-compliant chess engine written just for fun in C. Mochee relies heavily on an efficient search routine, evaluating positions only on material count and static piece-square-tables.

## Challenge Mochee
Mochee plays as a bot on Lichess at ~2000 Elo. Play against it yourself at https://lichess.org/@/MocheeZero.

The bot runs on a late-2012 Mac mini powered by a 2.3 GHz Intel Core i7-3615QM and 8 GB of DDR3 RAM.

## Compiling Mochee

On Unix-like systems, install GNU Make, a C compiler, and the system C/POSIX headers using your distribution's package manager. For example, on Debian-based systems:

```sh
sudo apt install build-essential
```

On Unix-like systems, it should be easy to compile Mochee directly from the source code with the included Makefile in the folder `src`. 

It is recommended to run make help to see a list of make targets with corresponding descriptions.

```sh
cd src
make help
make release
```

## Documentation

- [Changelog](CHANGELOG.md)
- [Architecture overview](docs/architecture/README.md)
- [Motivation and roadmap](docs/motivation-and-roadmap.md)
