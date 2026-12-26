# Instalação, rigs e problemas

[English](../en/setup.md) · **Português (Brasil)**

## Abrir o painel

- **.deb do servidor ou tarball:** abra `http://IP-DO-STRATUM:4456` no navegador. A primeira
  página pede o token do painel que a instalação mostrou (veja [Linux](linux.md#deb-do-servidor)
  para lê-lo de novo).
- **App desktop (Linux ou Windows):** o próprio app abre o painel.

Uma instalação nova começa em **modo de instalação**: o painel funciona e a mineração fica
desligada até você aplicar uma configuração.

## A página de instalação

Abra **Configurações → Instalação**. Quatro passos:

1. **Endereço e nó.**
   - **Endereço de pagamento:** o seu endereço `keryx:`. Os blocos pagam para ele, e as rigs
     precisam entrar com ele.
   - **Nó:** o seu nó, `host:porta` (padrão `127.0.0.1:16110`). Adicione um segundo nó se tiver:
     ele assume quando o primeiro cai.
2. **Rede e painel.**
   - **Escuta dos rigs:** onde as rigs conectam (padrão `0.0.0.0:3333`).
   - **Segredo dos rigs:** opcional. Quando definido, as rigs precisam enviá-lo como senha.
   - **Endereço do painel:** `127.0.0.1:4456` deixa o painel só nesta máquina; `0.0.0.0:4456` o
     abre para a sua rede, e aí ele precisa de um **token do painel**.
3. **Escrow.** Veja [a chave de escrow](#a-chave-de-escrow) abaixo.
4. **Aplicar.** **Salvar e aplicar** grava a configuração e reinicia o servidor com ela.

## A chave de escrow

O seu endereço responde às requisições de IA da Keryx com uma chave de escrow que fica no
stratum. Para criá-la e ligá-la à sua carteira:

1. Clique em **Gerar chave de escrow**. A página mostra a chave pública.
2. Na sua carteira Keryx, abra **Authorise a miner** e cole essa chave pública.
3. A carteira devolve um certificado de 128 caracteres hex. Cole na página de instalação e clique
   em **Salvar cert**. A página diz se ele confere com o seu endereço e a sua chave.

Duas opções no mesmo passo:

- **O anúncio segue as rigs:** com um certificado salvo, os seus blocos levam a chave de escrow
  só enquanto uma rig aprovada na verificação está minerando. É isso que faz o seu endereço
  responder às requisições de IA, e evita anunciá-lo quando nenhuma rig consegue responder.
- **Rodar o resgatador de escrow:** junta o escrow maduro em lotes e o envia para o seu endereço
  de pagamento. Ele assina e envia transações reais.

**Faça backup da chave de escrow.** Ela não pode ser gerada de novo, e uma chave nova não abre as
auditorias que a antiga assinou. Ela fica na pasta `escrow` da pasta de dados:

| Instalação | Pasta de dados |
| --- | --- |
| .deb do servidor, tarball | `/var/lib/fckhash-keryx-stratum` |
| App desktop, Linux | `~/.local/share/fckhash-keryx-stratum` |
| App desktop, Windows | `%APPDATA%\fckhash-keryx-stratum` |

## Conectar as rigs

As rigs precisam do **[FCKHash 1.6.3](https://github.com/fearke85/fckhash-miner/releases/tag/v1.6.3) ou mais novo**. Em cada rig:

| Campo | Valor |
| --- | --- |
| Pool | `stratum+tcp://IP-DO-STRATUM:3333` |
| Carteira / usuário | `SEU-ENDERECO.NOME-DA-RIG` |
| Senha | o segredo dos rigs, ou qualquer coisa quando não há segredo |

Quando uma rig conecta, o stratum primeiro verifica se ela responde às requisições de IA de cada
tier que minera, com as placas dela. Isso leva alguns segundos por tier, até 40 segundos. Depois a
rig começa a minerar. O **Mapa** e a lista de rigs a mostram online, e um tier que falhou na
verificação aparece como falho.

## Problemas

| O que você vê | O que fazer |
| --- | --- |
| Uma rig conecta e desconecta a cada poucos segundos | O minerador é antigo demais ou falhou na verificação em todos os tiers. Atualize para o FCKHash 1.6.3 ou mais novo. A página **Logs** (ou o journal do serviço) diz por que a rig foi derrubada. |
| O painel diz *waiting for the node link* | O nó não está alcançável no endereço do passo 1, ainda não sincronizou ou é mais antigo que o keryx-node 1.7.0. Confira a porta RPC dele (`16110`). |
| O painel pede um token ou diz *token exigido* | Informe o token do painel (**Configurações**). No .deb do servidor ele está no `stratum.env`. |
| Rigs de outras máquinas não conectam | Abra as portas `3333` (TCP, e UDP quando uma rig usa QUIC) e `4457` no firewall da máquina do stratum. |
| Aplicar não reiniciou o servidor | Reinicie: `sudo systemctl restart fckhash-keryx-stratum`, ou feche e abra o app desktop. |

Ainda com problema? Abra uma [issue](https://github.com/fearke85/fckhash-stratum/issues) com a
versão, a sua plataforma e a página **Logs** em volta do problema.
