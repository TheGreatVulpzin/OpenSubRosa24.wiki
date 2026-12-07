# Como Compilar

## Requisitos

- Windows.
- Compilador Microsoft C para x86 (Visual Studio Build Tools). O projeto usa MSVC 14.50 (VS 2026 Build Tools) e Windows SDK 10.0.26100.0.
- CMake.
- Python 3.14. Os scripts não usam pacotes externos.

O build é x86 (32 bits). Abra um prompt "x86 Native Tools", ou defina `VCVARS` com o caminho do seu `vcvars32.bat`.

## Servidor

```bat
tools\build_server.bat
```

O resultado é `build\native\opensubrosa_server.exe`.

## Client

```bat
tools\build_native.bat subvulpes-client-native
```

O resultado é `build\hook\opensubrosa_client_native.exe`. Ele precisa dos dados do jogo e das DLLs do pacote do client. Para montar um pacote, veja [docs/release.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/release.md).

## Ferramentas de verificação

```bat
tools\build_hook.bat
```

O resultado fica em `build\hook\`:

| Arquivo | O que é |
| --- | --- |
| `opensubrosa_server.exe` | O servidor standalone. |
| `opensubrosa_server_record.exe` | O servidor com um gravador. |
| `wsock32.dll` | Uma DLL de hook para o servidor original. |
| `harness.exe` | Compara cada função com o original nas chamadas gravadas. |

## CI

O CI compila o servidor e o client a cada push na `main` e a cada pull request. Veja `.github/workflows/ci.yml`.
