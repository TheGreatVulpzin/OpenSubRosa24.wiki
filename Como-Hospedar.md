# Como Hospedar um Servidor

## Requisitos

- Windows.
- O pacote do servidor inclui `data/`.
- Uma porta UDP que os jogadores consigam alcançar.

## Download e primeira execução

1. Abra [Releases](https://github.com/TheGreatVulpzin/OpenSubRosa24/releases).
2. Baixe `OpenSubRosa-server-<version>.zip`.
3. Extraia o zip em uma pasta nova.
4. Abra `opensubrosa_launcher.exe`.
5. Abra **Server settings**.
6. Defina o nome do servidor, o limite de jogadores (2 a 128), o tempo de rodada (1 a 30 minutos), a porta UDP (27584 por padrão) e a senha de admin.
7. Clique em **Save**.
8. Abra **Server** e clique em **Start**.

O painel mostra o `SV_LOG` ao vivo, os jogadores e a velocidade dos ticks.

O launcher cria `config.txt` na primeira execução e uma senha de admin nova. Use **Show** para ver a senha. O launcher não inicia o servidor com a senha vazia. Mantenha o `config.txt` privado.

## config.txt

O launcher grava as chaves do servidor no `config.txt`:

| Chave | Significado |
| --- | --- |
| `servername` | Nome na lista de servidores. |
| `maxnumofplayers` | Limite de jogadores, 2 a 128. Padrão 16. |
| `roundtime` | Tempo de rodada em minutos, 1 a 30. Padrão 7. |
| `port` | Porta UDP. Padrão 27584. |
| `serverpassword` | Senha de admin. Não compartilhe. |
| `gametype` | Tipo de jogo. Padrão 3. |

## Rede

1. Libere a porta UDP 27584 (ou a sua) no firewall do Windows.
2. Redirecione a mesma porta UDP no roteador.
3. Passe para os jogadores o seu IP público e a porta.

Se não puder abrir a porta, use uma rede virtual como o Radmin VPN. O host e os jogadores entram na mesma rede, e os jogadores conectam no IP do host.

O servidor envia um heartbeat para o master server. A lista pública depende desse servidor. Servidores da rede local são encontrados por broadcast.

## Admin

No chat do jogo, digite:

```
/admin SENHA
```

Depois de 5 tentativas erradas o comando para. Um admin pode usar:

| Comando | Efeito |
| --- | --- |
| `/hlist`, `/list1`, `/list2`, `/list3` | Lista humanos e conexões. |
| `/godmode` | Alterna o god mode. |
| `/heli` | Cria um helicóptero perto de você. |
| `/phone` | Dá um telefone para você. |
| `/arm` | Arma o seu humano. |
| `/cash` | Adiciona 100000 ao seu dinheiro. |
| `/resetgame` | Começa uma rodada nova. |
| `/kick NOME` | Expulsa um jogador e adiciona o IP à lista de kick. |
| `/ban1 N`, `/bany T`, `/bann` | Escolhe, bane ou limpa uma conta. |
| `/give N M` | Adiciona M à conta N. |
| `/message TEXTO` | Envia uma mensagem para todos. |
| `/clearkick` | Esvazia a lista de kick. |

O log ao vivo e o log salvo escondem a senha e todo o texto depois de `/admin `.

## Logs e parada

- O painel ao vivo lê `logs/server.log`.
- **Save Log** exporta apenas o `server.log` atual como texto.
- Clique em **Stop**, ou feche o launcher. O servidor para entre os ticks. O launcher espera até 15 segundos.

## Atualizar e fazer backup

- **Check for updates** procura uma release mais nova e confere o SHA-256 do zip.
- As atualizações mantêm `config.txt`, `data/` e `user/`.
- Faça backup de `config.txt`, `data/` e `user/` antes de uma mudança grande.
- As contas ficam em `user/server.srk`.

## Modo Debug

**Debug Mode** em Launcher settings mostra a aba Debug. Ctrl+Shift+D alterna. Ela guarda os presets de teste, os controles de captura, os testes anteriores e **Pack this test**.

## Mais recursos

Para plugins, uma UI melhor e ferramentas de admin, use o [SubVulpes](https://github.com/TheGreatVulpzin/SubVulpes).
