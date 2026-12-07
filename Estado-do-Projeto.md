# Estado do Projeto

O servidor e o client estão reescritos em C.

- Cerca de 49.000 linhas de C em `src/client`, `src/game`, `src/net`, `src/common` e `src/server` (52.659 com headers).
- A saída do Ghidra em `src/lifted/` (cerca de 30.000 linhas) fica como referência congelada para as verificações. Os builds normais não a usam.
- O servidor normal compila com `tools\build_server.bat` e o client nativo com `tools\build_native.bat subvulpes-client-native`.

## Verificação

O gate roda cada chamada gravada no código limpo e no executável original, com a mesma memória, e compara o resultado bit a bit. As contagens estão em `data/gate/*.baseline.json` e nunca podem cair.

## Cobertura

- 619 das 1.284 funções do client não têm chamada gravada. São principalmente a biblioteca GLee, os carregadores de imagem de formatos que o jogo não abre, os loops dos editores e o teste de voz.
- O tempo de um frame só foi comparado com o original no menu principal.
- O client nativo foi jogado por um testador em um servidor Alpha 24.

## Segurança

Leia o [SECURITY.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/SECURITY.md) antes de relatar um problema de segurança. Os problemas conhecidos e as correções planejadas estão em [docs/ideas.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/ideas.md) e [docs/protocol.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/protocol.md).

## Versões

Uma tag `vX.Y.Z` gera uma release com um zip do servidor e um do client. O jogo mostra a tag no menu principal e no título da janela. Veja [docs/release.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/release.md).
