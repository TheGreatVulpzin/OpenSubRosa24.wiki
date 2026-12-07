# Como Testar

## O que o CI roda

O CI roda estes testes sem os arquivos do jogo:

- `python -I tools/ci/check_repo.py`
- `python tools/net/test_srpacket.py`
- `tools\build_hook.bat` (MSVC x86)
- `build\hook\check_types.exe`
- `build\hook\test_verify.exe`
- `python -I instrumentation/lift/lint.py`
- `tools\build_server.bat`
- `tools\build_native.bat subvulpes-client-native subvulpes-client-native-smoke`

## Teste completo

O teste completo precisa dos arquivos originais do jogo e das gravações. Eles não estão no repositório.

1. Coloque os arquivos do jogo em `original/`.
2. Confira os hashes:

   ```bash
   python -I tools/re/manifest.py check
   ```

3. Rode o pipeline:

   ```bash
   bash instrumentation/lift/pipeline.sh
   ```

   Ele faz o lift, compila e roda o gate rápido. Use `--full` para rodar todas as gravações. O gate falha quando uma contagem de "calls same" cai.

4. Rode o smoke test do client:

   ```bash
   bash tools/native_test.sh --hidden menus level
   ```

   Ele compila o client e roda os cenários de menus e level. As capturas vão para `C:\svnt\plain`.

## Gate

O gate roda cada chamada gravada no código limpo e no executável original, com a mesma memória, e compara o resultado bit a bit. As contagens estão em `data/gate/*.baseline.json`. Uma contagem nunca pode cair.

- Gate rápido: `bash instrumentation/lift/pipeline.sh`
- Gate completo: `bash instrumentation/lift/pipeline.sh --full`
- Todas as chamadas gravadas: `python -I instrumentation/lift/gate.py --all-calls`

As gravações curtas em `data/gate/` não têm dados pessoais. Veja [docs/gate_data.md](https://github.com/TheGreatVulpzin/OpenSubRosa24/blob/main/docs/gate_data.md).
