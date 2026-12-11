<img src="https://raw.githubusercontent.com/rafflesia-chess/rafflesia/main/logo.svg" align="right" height="139" alt="rafflesia logo, a red flower with five spotted petals and a white chess knight in its cup, in front of green leaves" />

# Rafflesia

Rafflesia is a chess engine written in JavaScript, with a neural network as its evaluation. The whole engine is one file of 158 KB, or 95 KB compressed, without dependencies or opening book. It runs in a browser, in Node and in any chess program that speaks UCI.

You can play against it at [rafflesia-chess.github.io](https://rafflesia-chess.github.io/), at five levels and with clocks.

## Repositories

- [rafflesia](https://github.com/rafflesia-chess/rafflesia): the engine, its UCI command line, tests and the scripts that play and tune it.
- [rafflesia-chess.github.io](https://github.com/rafflesia-chess/rafflesia-chess.github.io): the page to play against the engine, built with its latest release.
- [rafflesia-r](https://github.com/rafflesia-chess/rafflesia-r): an R package that reads, analyses and draws chess games in tidy tables, with the engine run through V8 ([documentation](https://rafflesia-chess.github.io/rafflesia-r/)).

## Strength

Against Stockfish 18 at one second a move, version 0.7.0 scored 25.0 % at `UCI_Elo` 3190, the strongest level, about 3000 on Stockfish's own scale. Against Avalanche 1.2.0 of the [CCRL blitz list](https://computerchess.org.uk/ccrl/404/) the same search with the same network reached about 3165. Neither figure is an official rating or comparable with the ratings of human players. Every change to the search or the evaluation stays only when it wins a match against the version before it.

The engine is free under the MIT licence. The name is that of the largest flower in the world.
