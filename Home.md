## Welcome to the Multi Variant Stockfish Wiki!

Multi Variant Stockfish is a fork of [Official Stockfish](https://github.com/official-stockfish/Stockfish) specialized to play chess and some chess [variants](https://en.lichess.org/variant):
- [Crazyhouse](https://en.lichess.org/variant/crazyhouse)
- [Atomic](https://en.lichess.org/variant/atomic)
- [Horde](https://en.lichess.org/variant/horde)
- [King of the Hill](https://en.lichess.org/variant/kingOfTheHill)
- [Racing Kings](https://en.lichess.org/variant/racingKings)
- [Giveaway](https://en.lichess.org/variant/antichess)
- [Three-Check](https://en.lichess.org/variant/threeCheck)
- [Chess960](https://en.lichess.org/variant/chess960) (played natively by Official Stockfish)
- [Losers](https://en.wikipedia.org/wiki/Losing_Chess#Variants_in_The_Encyclopedia_of_Chess_Variants) (wild17 on ICC)
- [Extinction](https://en.wikipedia.org/wiki/Extinction_chess)
- [Grid](https://en.wikipedia.org/wiki/Grid_chess)
- [Two kings](http://www.chessvariants.com/winning.dir/twokings.html) (wild9 on ICC)

Multi Variant Stockfish is currently used in these [lichess.org](https://en.lichess.org/) projects: 
- [lichess.org custom Stockfish](https://github.com/niklasf/Stockfish): as engine used to play against the users on lichess.org
- [fishnet: distributed Stockfish analysis for lichess.org](https://github.com/niklasf/fishnet): as engine running on contributed remote servers for games analysis on lichess.org
- [PNaCl Stockfish](https://github.com/niklasf/stockfish.pexe): as engine running in Chrome browser for your personal games analysis

If you are interested to play only Chess and/or Chess960, or to play Chess and/or Chess960 at maximum strength level possible, simply use Official Stockfish. Multi Variant Stockfish, even though using the same code base for Chess and Chess960, is a bit slower.

If you are interested to play with Multi Variant Stockfish, compile yourself a binary following [[Building Multi Variant Stockfish]] or download, according your OS and CPU architecture, the latest development snapshot build:

Operating System | Status | profile-build
--- | --- | ---
Linux | [![Travis CI](https://travis-ci.org/ddugovic/Stockfish.svg?branch=master)](https://travis-ci.org/ddugovic/Stockfish) | [x86_64](https://s3-us-west-2.amazonaws.com/variant-stockfish/ddugovic/master/stockfish-x86_64), [x86_64-modern](https://s3-us-west-2.amazonaws.com/variant-stockfish/ddugovic/master/stockfish-x86_64-modern), [x86_64-bmi2](https://s3-us-west-2.amazonaws.com/variant-stockfish/ddugovic/master/stockfish-x86_64-bmi2)
OS X | [![Travis CI](https://travis-ci.org/ddugovic/Stockfish.svg?branch=master)](https://travis-ci.org/ddugovic/Stockfish) | [x86_64](https://s3-us-west-2.amazonaws.com/variant-stockfish/ddugovic/master/stockfish-osx-x86_64)
Windows | [![Build status](https://ci.appveyor.com/api/projects/status/aeevqaqe30lrivka/branch/master?svg=true)](https://ci.appveyor.com/project/niklasf/stockfish-imnn1/branch/master) | [x86_64](https://s3-us-west-2.amazonaws.com/variant-stockfish/ddugovic/master/stockfish-windows-x86_64.exe), [x86_64-modern](https://s3-us-west-2.amazonaws.com/variant-stockfish/ddugovic/master/stockfish-windows-x86_64-modern.exe), [x86_64-bmi2](https://s3-us-west-2.amazonaws.com/variant-stockfish/ddugovic/master/stockfish-windows-x86_64-bmi2.exe)


## Multi Variant Stockfish: goal and workflow

The project has the goal to develop and to improve the playing strength of some chess variants not already played natively by Stockfish.

Each patch, with a new idea or an improvement for a variant, is tested with [Multi Variant Fishtest](https://github.com/ianfab/fishtest), in order to merge only code statistically proved to improve the variant playing strength.

Once at month the maintainers will merge the Official Stockfish new patches to keep up to date also the playing strength for Chess and Chess960, and will start, for each variant, a regression test:
- to measure the improvement of the playing strength of the variant: usually the improvement is due to the patches tested with Multi Variant Fishtest, though also the upstream patches could give some improvement from time to time.
- to spot up some upstream patches that could be a big regression for the variant.


## Multi Variant Stockfish: usage

The only new parameter is `UCI_Variant`.  Here is an example (type `uci` for a list of all parameters):

```
$ ./stockfish
Stockfish 2018-03-10 64 BMI2 Multi-Variant by D. Dugovic, F. Fichter et al.
setoption name UCI_Variant value crazyhouse
info string variant crazyhouse startpos rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR[] w KQkq - 0 1
position startpos
go depth 1
info depth 1 seldepth 1 multipv 1 score cp 194 nodes 20 nps 10000 tbhits 0 time 2 pv e2e3
bestmove e2e3
```

A Python consumer can be found at https://github.com/rpdelaney/python-chess-annotator .

UCI-compatible GUIs which implement the UCI_Variant option can be found at:
- CuteChess: https://github.com/cutechess/cutechess/releases
- PyChess: https://github.com/pychess/pychess/releases
- WinBoard: http://hgm.nubati.net/WinBoard-AA.zip or http://open-aurec.com/wbforum/viewtopic.php?f=19&t=53680 or [source](http://hgm.nubati.net/cgi-bin/gitweb.cgi)

## How Multi Variant Fishtest works

Multi Variant Fishtest, a fork of [Fishtest](https://github.com/glinscott/fishtest), is a distributed tasks queue for testing new ideas and improvements for multi variant chess engines through self playing. The main instance for Multi Variant Stockfish is:

http://35.161.250.236:6543/tests

Developers submit patches with new ideas and improvements, CPU contributors install a fishtest worker on their computers to play some chess games in the background to help the developers testing the patches.

The fishtest worker:
- automatically connects to the server to download: a chess opening book, the [cutechess-cli](https://github.com/cutechess/cutechess) chess game manager and the chess engine sources (for the current master and for the patch with the new idea) that will be compiled according to the type of worker platform.
- starts a batch of games using cutechess-cli.
- uploads the games results on the server.

The fishtest server:
- provides several test templates to generate tests for the patches.
- manages the queue of the tests according customizable priorities.
- computes statistics from the game results sent by the workers.
- updates and publishes the results of ongoing tests.
- stops tests when they are statistically significant and publishes the final tests results.

## How to contribute

If you are a developer, fork [Multi Variant Stockfish](https://github.com/ddugovic/Stockfish) and contribute some patches for some variants, following the instructions in [[Creating my first test]] to submit tests.
You can also contribute to improve [Multi Variant Fishtest](https://github.com/ianfab/fishtest), to test a patch locally on your computer simply follow [[Installing a development multi variant fishtest server on Ubuntu]].

Even if you don't know programming yet, you can help the Multi Variant Stockfish developers to improve the chess engine by connecting your computer to the Multi Variant Fishtest following these instructions:
- [[Running the worker on Linux]]
- [[Running the worker on Windows]]
- [[Running the worker on AWS EC2]]
