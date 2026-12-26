# Linux

[English](../en/linux.md) · **Português (Brasil)**

Três pacotes; escolha um por máquina:

| Você quer | Pacote |
| --- | --- |
| Um servidor que roda sozinho, controlado pelo navegador | [.deb do servidor](#deb-do-servidor) (Ubuntu / Debian) ou o [tarball](#qualquer-distribuição-tarball) (qualquer distribuição com systemd) |
| Uma janela no desktop que liga e desliga o servidor | [App desktop](#app-desktop) |

O .deb do servidor e o app desktop não podem ser instalados juntos: os dois rodam o mesmo servidor
nas mesmas portas.

Requisitos: x86_64, glibc 2.35 ou mais novo (Ubuntu 22.04+, Debian 12+) e um nó Keryx
sincronizado (keryx-node 1.7.0 ou mais novo).

## .deb do servidor

```sh
wget https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb
sudo apt install ./fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb
```

A instalação cria o usuário de serviço `fckhash-keryx-stratum` e liga o serviço em **modo de
instalação**: o painel fica no ar e a mineração fica desligada. Ela mostra o endereço do painel e
o token dele:

```
FCKHASH STRATUM is in setup mode. Open the panel to finish:
  http://192.0.2.10:4456
  panel token: 3f9c…
```

Abra esse endereço, informe o token e siga o [guia de instalação](setup.md). **Salvar e aplicar**
reinicia o serviço com as suas configurações.

Se perder o token, ele está no arquivo de configuração:

```sh
sudo grep STRATUM_PANEL_TOKEN /var/lib/fckhash-keryx-stratum/config/stratum.env
```

No dia a dia:

```sh
systemctl status fckhash-keryx-stratum
journalctl -u fckhash-keryx-stratum -f
sudo systemctl restart fckhash-keryx-stratum
```

**Atualizar:** instale o .deb novo do mesmo jeito. Configuração, chave de escrow e histórico
ficam.

**Remover:** `sudo apt remove fckhash-keryx-stratum`. A pasta de dados
`/var/lib/fckhash-keryx-stratum` fica, mesmo com `purge`: ela guarda a sua chave de escrow. Faça
backup antes de apagá-la.

## Qualquer distribuição (tarball)

```sh
wget https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz
tar -xzf fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz
cd fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu
sudo ./install.sh install --panel 0.0.0.0:4456
```

O `install.sh` coloca o servidor em `/usr/local/bin`, grava
`/var/lib/fckhash-keryx-stratum/config/stratum.env` e liga um serviço systemd em modo de
instalação. Um painel aberto para a rede ganha um token, gravado nesse arquivo como
`STRATUM_PANEL_TOKEN`. Opções úteis:

| Opção | O que faz |
| --- | --- |
| `--address keryx:...` | o seu endereço de pagamento: pula o modo de instalação |
| `--node host:porta` | o seu nó (padrão `127.0.0.1:16110`) |
| `--panel 127.0.0.1:4456` | deixa o painel só nesta máquina |
| `--user` | instala para o seu usuário, sem root |
| `--yes` | nunca pergunta |

```sh
sudo ./install.sh status
sudo ./install.sh uninstall          # mantém a pasta de dados
```

Também dá para rodar à mão: `./fckhash-keryx-stratum --help`.

## App desktop

```sh
wget https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-stratum-app_0.1.0-beta.4_amd64.deb
sudo apt install ./fckhash-stratum-app_0.1.0-beta.4_amd64.deb
```

Abra **FCKHASH STRATUM** no menu de aplicativos. O app liga o servidor nesta máquina quando você
pede e o desliga quando você fecha a janela. A pasta de dados dele é
`~/.local/share/fckhash-keryx-stratum`. Ele também conecta a um stratum rodando em outra máquina
(**Configurações**, endereço do servidor e token).

Próximo: [guia de instalação](setup.md).
