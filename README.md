# Atlas crossword

A geography crossword game for children. Solve the clues, watch each name appear on a world map, then colour the map your way.

**Play:** https://little-star-game-studio.github.io/atlas-crossword/

## How it plays

Atlas, a silly globe, and Mini Cruci, a girl in a crossword dress, open with a short story that teaches the game by playing it. They chat now and then during a puzzle, and every chat can be skipped or turned off. The opening plays by itself and says when to watch and when to tap.

Every category has at least six games before a word comes back. The game remembers, on the player's own device, which words they have had.

The voices are computer-made recordings in `voice/`, created with [Goonj](https://huggingface.co/BH-Builds/goonj-1-82M) (Apache 2.0). Puzzles that players make themselves are read by the device's own voice. A tiger gives riddles and picture hints. Each puzzle ends with balloons to pop and a map to paint.

The crossword, clue and keyboard always fit on one screen, on phones and tablets, upright or sideways.

## Themes

Countries, cities, India, rivers and peaks, animals, map words, a mix with oceans and seas, and a maker for your own crossword.

## Good to know

- The whole game is one file, `index.html`. There is nothing to install or build.
- Three looks to choose from, with sound effects and optional music made in the browser, so there are no audio files.
- Progress is saved only in the player's own browser.
- The world outline comes from [Apache ECharts](https://echarts.apache.org/) 4.9.0, loaded from jsDelivr. The font is Baloo 2 from Google Fonts.
- India's borders follow Indian maps. Some of those edges are drawn by hand and are approximate.

Made by Little Star Game Studio.
