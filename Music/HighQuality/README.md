# High-quality music for the mobile game

These are the music files the game bundled before its build-size reduction.
The game now ships smaller versions and downloads these on request
(Audio settings → High quality music).

- File names are the game's resource names. Do not rename them.
- `catalog.json` lists each file with its size and SHA-256. The game checks both.
- After adding or replacing a file, regenerate the catalog from the game repo:
  `node tools/prepare-hq-music-hosting.mjs <this folder>`
- The concert and Spirit tracks here are the louder game masters, not the
  originals elsewhere in this repo. Replacing them with the originals makes
  those tracks play quieter in the game.
