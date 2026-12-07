# How to Build

## Requirements

- Windows.
- Microsoft C compiler for x86 (Visual Studio Build Tools). The project uses MSVC 14.50 (VS 2026 Build Tools) and Windows SDK 10.0.26100.0.
- CMake.
- Python 3.14. The scripts have no external packages.

The build is x86 (32 bit). Open an "x86 Native Tools" prompt, or set `VCVARS` to the path of your `vcvars32.bat`.

## Server

```bat
tools\build_server.bat
```

The result is `build\native\opensubrosa_server.exe`.

## Client

```bat
tools\build_native.bat subvulpes-client-native
```

The result is `build\hook\opensubrosa_client_native.exe`. It needs the game data and DLL files of the client package. To make a package, see [docs/release.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/release.md).

## Verification tools

```bat
tools\build_hook.bat
```

The result is in `build\hook\`:

| File | What it is |
| --- | --- |
| `opensubrosa_server.exe` | The standalone server. |
| `opensubrosa_server_record.exe` | The server with a recorder. |
| `wsock32.dll` | A hook DLL for the original server. |
| `harness.exe` | Compares each function with the original on recorded calls. |

## CI

CI builds the server and the client on each push to `main` and on each pull request. See `.github/workflows/ci.yml`.
