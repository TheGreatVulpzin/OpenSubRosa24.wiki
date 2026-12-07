# How to Host a Server

## Requirements

- Windows.
- The server package includes `data/`.
- A UDP port that players can reach.

## Download and first start

1. Open [Releases](https://github.com/TheGreatVulpzin/OpenSubRosa24/releases).
2. Download `OpenSubRosa-server-<version>.zip`.
3. Extract it into a new folder.
4. Open `opensubrosa_launcher.exe`.
5. Open **Server settings**.
6. Set the server name, the player limit (2 to 128), the round time (1 to 30 minutes), the UDP port (27584 by default) and the admin password.
7. Click **Save**.
8. Open **Server** and click **Start**.

The panel shows the live `SV_LOG` output, the players and the tick speed.

The launcher creates `config.txt` on first use and a new admin password. Use **Show** to see the password. The launcher does not start the server with an empty password. Keep `config.txt` private.

## config.txt

The launcher writes the server keys to `config.txt`:

| Key | Meaning |
| --- | --- |
| `servername` | Name in the server list. |
| `maxnumofplayers` | Player limit, 2 to 128. Default 16. |
| `roundtime` | Round time in minutes, 1 to 30. Default 7. |
| `port` | UDP port. Default 27584. |
| `serverpassword` | Admin password. Do not share it. |
| `gametype` | Game type. Default 3. |

## Network

1. Allow UDP 27584 (or your port) in the Windows firewall.
2. Forward the same UDP port in your router.
3. Give players your public IP and the port.

If you cannot open the port, use a virtual network such as Radmin VPN. The host and the players join the same network, and the players connect to the IP of the host.

The server sends a heartbeat to the master server. The public server list depends on that server. Servers on the local network are found by broadcast.

## Admin

In the game chat, type:

```
/admin PASSWORD
```

After 5 wrong tries the command stops. An admin can use:

| Command | Effect |
| --- | --- |
| `/hlist`, `/list1`, `/list2`, `/list3` | List humans and connections. |
| `/godmode` | Toggle god mode. |
| `/heli` | Create a helicopter near you. |
| `/phone` | Give you a phone. |
| `/arm` | Arm your human. |
| `/cash` | Add 100000 to your money. |
| `/resetgame` | Start a new round. |
| `/kick NAME` | Kick a player and add the IP to the kick list. |
| `/ban1 N`, `/bany T`, `/bann` | Choose, ban or clear an account. |
| `/give N M` | Add M to account N. |
| `/message TEXT` | Send a message to everybody. |
| `/clearkick` | Empty the kick list. |

The live log and the saved log mask the password and all text after `/admin `.

## Logs and stop

- The live panel reads `logs/server.log`.
- **Save Log** exports only the current `server.log` as text.
- Click **Stop**, or close the launcher. The server stops between ticks. The launcher waits up to 15 seconds.

## Update and backup

- **Check for updates** finds a newer release and checks the zip SHA-256.
- Updates keep `config.txt`, `data/` and `user/`.
- Back up `config.txt`, `data/` and `user/` before a big change.
- Accounts are in `user/server.srk`.

## Debug mode

**Debug Mode** in Launcher settings shows the Debug tab. Ctrl+Shift+D toggles it. It keeps the test presets, capture controls, past tests and **Pack this test**.

## More features

For plugins, a better UI and admin tools, use [SubVulpes](https://github.com/TheGreatVulpzin/SubVulpes).
