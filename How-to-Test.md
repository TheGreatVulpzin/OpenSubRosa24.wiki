# How to Test

## What CI runs

CI runs these checks without the game files:

- `python -I tools/ci/check_repo.py`
- `python tools/net/test_srpacket.py`
- `tools\build_hook.bat` (MSVC x86)
- `build\hook\check_types.exe`
- `build\hook\test_verify.exe`
- `python -I instrumentation/lift/lint.py`
- `tools\build_server.bat`
- `tools\build_native.bat subvulpes-client-native subvulpes-client-native-smoke`

## Full test

The full test needs the original game files and the recordings. They are not in the repository.

1. Put the game files in `original/`.
2. Check the hashes:

   ```bash
   python -I tools/re/manifest.py check
   ```

3. Run the pipeline:

   ```bash
   bash instrumentation/lift/pipeline.sh
   ```

   It lifts, builds and runs the quick gate. Add `--full` to run every recording. The gate fails when a "calls same" count drops.

4. Run the client smoke test:

   ```bash
   bash tools/native_test.sh --hidden menus level
   ```

   This builds the client and runs the menus and level scenarios. The captures go to `C:\svnt\plain`.

## Gate

The gate runs each recorded call on the clean code and on the original executable, with the same memory, and compares the result bit by bit. The counts are in `data/gate/*.baseline.json`. A count must never drop.

- Quick gate: `bash instrumentation/lift/pipeline.sh`
- Full gate: `bash instrumentation/lift/pipeline.sh --full`
- Every recorded call: `python -I instrumentation/lift/gate.py --all-calls`

The short recordings in `data/gate/` hold no personal data. See [docs/gate_data.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/gate_data.md).
