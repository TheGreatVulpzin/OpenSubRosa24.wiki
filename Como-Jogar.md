# Como Jogar

## Requisitos

- Windows. O client é um programa de 32 bits e roda em Windows 64 bits.
- Uma placa de vídeo com suporte a OpenGL.
- O zip do client inclui os dados do jogo (`data`, `shader`, `sound`, `texture`) e as DLLs. Você não precisa do jogo original para jogar.

## Download e extração

1. Abra [Releases](https://github.com/TheGreatVulpzin/OpenSubRosa24/releases).
2. Baixe `OpenSubRosa-client-<version>.zip` e, se quiser, o arquivo `.sha256`.
3. Extraia o zip em uma pasta nova. Não extraia sobre uma instalação antiga.
4. Mantenha a estrutura de pastas. O executável precisa das pastas `data`, `shader`, `sound` e `texture` e das DLLs ao lado dele.

## Abrir o jogo

1. Abra `opensubrosa_client.exe`.
2. Clique no **Join** para abrir a lista de servidores.
3. Escolha um servidor e entre.
4. Para jogar sozinho, clique no **Demo** ou no **Demo 2**.

O título da janela e o menu principal mostram a versão da release. A versão de rede na lista de servidores é **Alpha 24**.

## Lista de servidores

A lista tem duas partes:

- Servidores da sua rede local, encontrados por broadcast.
- Servidores do master server público.

A lista pública vem do master server da Cryptic Sea. Se esse servidor não responder, a lista pública pode ficar vazia. Você ainda pode entrar em um servidor da sua rede local.

O servidor cria a sua conta quando você entra nele pela primeira vez.

## Configurações

O menu de opções tem:

- Window, Fullscreen e Borderless Window.
- A resolução e a escala de resolução.
- O Master Server IP.
- Áudio, voz e controles.

O client guarda as configurações e as contas em `%USERPROFILE%\Documents\Sub Rosa`:

- `config.txt`: vídeo, áudio, controles e o endereço do master server.
- `client.srk`: a lista de contas.

Detalhes e as chaves do `config.txt`: [docs/client/window.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/client/window.md).

## Atualizar

1. Baixe o zip novo do client.
2. Extraia em uma pasta nova.
3. Suas configurações e contas continuam em `Documents\Sub Rosa`.

## Problemas

- **Lista de servidores vazia.** O master server pode não responder. Tente um servidor da sua rede local.
- **Frame antigo no OBS, no Parsec ou na Ferramenta de Captura.** Em uma placa NVIDIA, defina "Vulkan/OpenGL present method" como "Prefer layered on DXGI Swapchain" no Painel de Controle da NVIDIA.
- **Aviso do SmartScreen.** O programa é novo e não tem assinatura. Compare o SHA-256 do zip com o arquivo `.sha256` da release.
- **DLL ausente.** Extraia o zip completo. Não mova o executável sozinho para outra pasta.

## Mais recursos

O client nativo mantém o comportamento original com algumas mudanças de qualidade de vida. Para um client com recursos extras e assets personalizados, use o [OverRosa](https://github.com/TheGreatVulpzin/OverRosa).
