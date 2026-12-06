<img src="https://raw.githubusercontent.com/rafflesia-chess/rafflesia/main/logo.svg" align="right" height="139" alt="rafflesia logo, a red flower with five spotted petals and a white chess knight in its cup, in front of green leaves" />

# Rafflesia

Rafflesia is a chess engine written in JavaScript. It aims to play as well as it can in as few kilobytes as possible: the whole engine is one file of 29 KB, 11 KB compressed, without dependencies, opening book or neural network. It runs in a browser, in Node and in any chess program that speaks UCI.

You can play against it at [rafflesia-chess.github.io](https://rafflesia-chess.github.io/), at six levels and with clocks.

## Repositories

- [rafflesia](https://github.com/rafflesia-chess/rafflesia): the engine, its UCI command line, tests and the scripts that play and tune it.
- [rafflesia-chess.github.io](https://github.com/rafflesia-chess/rafflesia-chess.github.io): the page to play against the engine, built with its latest release.

## Strength

Against Stockfish 18 at one second a move, version 0.4.0 scored 67.7 % at `UCI_Elo` 2800 and 29.7 % at 3000, about 2890 on Stockfish's own scale. Against four engines of the [CCRL blitz list](https://computerchess.org.uk/ccrl/404/) it reached about 2850. Neither figure is an official rating or comparable with the ratings of human players. Every change to the search or the evaluation stays only when it wins a match against the version before it.

The engine is free under the MIT licence. The name is that of the largest flower in the world.
