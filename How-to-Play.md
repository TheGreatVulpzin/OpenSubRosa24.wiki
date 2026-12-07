# How to Play

## Requirements

- Windows. The client is a 32-bit program and runs on 64-bit Windows.
- A video card with OpenGL support.
- The client zip includes the game data (`data`, `shader`, `sound`, `texture`) and the DLL files. You do not need the original game to play.

## Download and extract

1. Open [Releases](https://github.com/TheGreatVulpzin/OpenSubRosa24/releases).
2. Download `OpenSubRosa-client-<version>.zip` and, if you want, its `.sha256` file.
3. Extract the zip into a new folder. Do not extract it over an old install.
4. Keep the folder structure. The executable needs the `data`, `shader`, `sound` and `texture` folders and the DLL files next to it.

## Start the game

1. Open `opensubrosa_client.exe`.
2. Click **Join** to open the server list.
3. Pick a server and join.
4. To play alone, click **Demo** or **Demo 2**.

The window title and the main menu show the release version. The network version in the server list is **Alpha 24**.

## Server list

The list has two parts:

- Servers on your local network, found by broadcast.
- Servers from the public master server.

The public list comes from the Cryptic Sea master server. If that server does not answer, the public list can be empty. You can still join a server on your local network.

The server creates your account when you join it for the first time.

## Settings

The options menu has:

- Window, Fullscreen and Borderless Window.
- The resolution and the resolution scale.
- The Master Server IP.
- Audio, voice and controls.

The client keeps its settings and accounts in `%USERPROFILE%\Documents\Sub Rosa`:

- `config.txt`: video, audio, controls and the master server address.
- `client.srk`: the list of accounts.

Details and the `config.txt` keys: [docs/client/window.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/client/window.md).

## Update

1. Download the new client zip.
2. Extract it into a new folder.
3. Your settings and accounts stay in `Documents\Sub Rosa`.

## Problems

- **Empty server list.** The master server may not answer. Try a server on your local network.
- **Old frame in OBS, Parsec or the Snipping Tool.** On an NVIDIA card, set "Vulkan/OpenGL present method" to "Prefer layered on DXGI Swapchain" in the NVIDIA Control Panel.
- **SmartScreen warning.** The program is new and unsigned. Compare the SHA-256 of the zip with the `.sha256` file of the release.
- **Missing DLL.** Extract the full zip. Do not move the executable alone to another folder.

## More features

The native client keeps the original behavior with some quality of life changes. For a client with extra features and custom assets, use [OverRosa](https://github.com/TheGreatVulpzin/OverRosa).
