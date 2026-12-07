# Project State

The server and the client are rewritten in C.

- About 49,000 lines of C in `src/client`, `src/game`, `src/net`, `src/common` and `src/server` (52,659 with headers).
- The Ghidra output in `src/lifted/` (about 30,000 lines) stays as a frozen reference for the checks. The normal builds do not use it.
- The normal server builds with `tools\build_server.bat` and the native client with `tools\build_native.bat subvulpes-client-native`.

## Verification

The gate runs each recorded call on the clean code and on the original executable, with the same memory, and compares the result bit by bit. The counts are in `data/gate/*.baseline.json` and must never drop.

## Coverage

- 619 of the 1,284 client functions have no recorded call. They are mostly the GLee library, the image loaders for formats the game does not open, the loops of the editors and the voice test.
- The time of a frame was compared with the original only at the main menu.
- The native client was played by one tester on an Alpha 24 server.

## Security

Read [SECURITY.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/SECURITY.md) before you report a security problem. The known problems and planned fixes are in [docs/ideas.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/ideas.md) and [docs/protocol.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/protocol.md).

## Versions

One tag `vX.Y.Z` makes one release with a server zip and a client zip. The game shows the tag in the main menu and in the window title. See [docs/release.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/release.md).
