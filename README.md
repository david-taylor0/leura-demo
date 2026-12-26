# Leura

An engine for the board game [Hive](https://en.wikipedia.org/wiki/Hive_(game)), a two-player strategy game like chess but with no board: the pieces themselves form the playing area, and you win by surrounding the other player's queen.

![Leura analyzing a game on its analysis board](media/analysis.gif)

- **Search:** alpha-beta in C++, 9 million positions a second in benchmarks, on one core of an Intel i7-1260P
- **Evaluation:** logistic regression, fitted to 1 million positions from 30,000 human games
- **Testing:** changes to how it plays are kept or dropped by sequential tests (SPRT) on self-play matches
- **Strength:** 87.5% over 100 games against [nokamute](https://github.com/edre/nokamute), an established open-source engine

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/elo-dark.svg">
  <img src="media/elo-light.svg" alt="Elo of each Leura version against nokamute, from −374 for v0 to +413 for v8">
</picture>

## About

Built by David Taylor with Claude Code: I worked on the engine's design and decided what to build, test and keep, and Claude Code wrote the code.

The code is private, but I'm happy to demo it or walk through it.

Hive is a game by Gen42 Games. Leura is an independent project, not affiliated with or endorsed by Gen42.
