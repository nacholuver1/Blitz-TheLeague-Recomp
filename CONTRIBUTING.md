# Contributing

Thank you for wanting to help. Bug fixes and new features are both welcome. For a large change, please open an
issue first so we can agree on it before you write it.

## Never include game files

No disc images, game files, textures, audio, video, saves or anything from the `game` folder, or code translated from the game's executable, in a commit, an issue or a pull request.

## Making a change

- Build as described in the README under "Building from source".
- Changes to the ReXGlue SDK (`deps/rexglue-sdk`) go in as a patch file in `patches/`, not as a moved submodule.
  Add it to the apply list in the README and check `tools/build_linux.sh` applies it too.
- Never commit anything from `game/`, `blitz/generated/` or `blitz/out/`.
- New features are **off by default**, so players who change nothing see no difference.
- A new player option needs a settings key, a command-line flag, and its entry in the README and
  `recomplauncher.json`.
- Reuse only code whose license allows it in a MIT project, and credit it. No unlicensed code.

## In your pull request, say

- what changes for the player;
- what you tested, and on what hardware and operating system;
- what you could not test.

The maintainer may not have your hardware. Such features are marked experimental or community supported.

## AI assistance

This project is built with AI help and says so. You may use it too; please say that you did, and only send what
you have checked yourself.

Contributions are released under the project's [MIT license](LICENSE).
