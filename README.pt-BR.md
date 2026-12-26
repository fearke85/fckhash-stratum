# FCKHASH STRATUM

[English](README.md) · **Português (Brasil)**

Um servidor stratum privado para Keryx. Você roda na sua própria máquina, junto do seu próprio nó,
e aponta as suas próprias rigs para ele. Não é uma pool: há um dono, um endereço de pagamento, e
todo bloco vai para ele.

[![release](https://img.shields.io/badge/release-0.1.0-beta.4-c2410c)](https://github.com/fearke85/fckhash-stratum/releases/tag/v0.1.0-beta.4)
![Linux](https://img.shields.io/badge/Linux-glibc%202.35%2B-3a9a3a)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-3a9a3a)

> [!WARNING]
> **0.1.0-beta.4 é uma pre-release de teste.** Rode primeiro ao lado do que você já usa, com poucas
> rigs, e mantenha um backup da sua chave de escrow. Relate problemas em
> [Issues](https://github.com/fearke85/fckhash-stratum/issues).

## O que ele faz

- **Minera no seu próprio nó.** As rigs recebem trabalho do seu nó e os blocos delas vão direto
  para ele. Um segundo nó assume quando o primeiro cai.
- **Protege o seu endereço de strikes de requisições de IA.** Uma rig só recebe trabalho de um
  tier depois de provar que responde às requisições daquele tier. Enquanto nenhuma rig consegue
  responder, nada é anunciado para aquele tier.
- **Cobre uma rig ausente.** Outra rig com a mesma placa pode responder a auditoria de uma rig que
  saiu do ar.
- **Resgata o seu escrow.** Opcionalmente junta as saídas de escrow maduras em lotes e as envia
  para o seu endereço de pagamento.
- **Mostra tudo num painel**, em português e inglês: rigs, blocos, o mapa ao vivo das ligações,
  requisições de inferência e auditorias, escrow e lotes de resgate, logs e uma instalação passo a
  passo.

## Download: 0.1.0-beta.4 (2026-12-26)

| Plataforma | Arquivo | O que é | Guia |
| --- | --- | --- | --- |
| Servidor Linux | [fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb) | serviço systemd, painel no navegador | [Linux](docs/pt-BR/linux.md) |
| Servidor Linux | [fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz) | o servidor e o script de instalação, qualquer distribuição | [Linux](docs/pt-BR/linux.md#qualquer-distribuição-tarball) |
| Linux desktop | [fckhash-stratum-app_0.1.0-beta.4_amd64.deb](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-stratum-app_0.1.0-beta.4_amd64.deb) | o painel como app, com o servidor dentro | [Linux](docs/pt-BR/linux.md#app-desktop) |
| Windows | [fckhash-stratum-app_0.1.0-beta.4_x64-setup.exe](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-stratum-app_0.1.0-beta.4_x64-setup.exe) | o painel como app, com o servidor dentro | [Windows](docs/pt-BR/windows.md) |

O que mudou: [CHANGELOG](CHANGELOG.md). Os checksums estão na
[página da release](https://github.com/fearke85/fckhash-stratum/releases/tag/v0.1.0-beta.4).

## Requisitos

- **Um nó Keryx seu**, keryx-node 1.7.0 ou mais novo, sincronizado, com a porta RPC (`16110` por padrão) alcançável pelo
  stratum. Na maioria das instalações os dois rodam na mesma máquina.
- **Rigs com [FCKHash 1.6.3](https://github.com/fearke85/fckhash-miner/releases/tag/v1.6.3) ou mais novo.** Mineradores mais antigos conectam mas são recusados:
  não conseguem mostrar que respondem às requisições de IA.
- **Linux** x86_64 com glibc 2.35 ou mais novo (Ubuntu 22.04+, Debian 12+), ou **Windows** 10 / 11
  x64.
- **Portas:** as rigs conectam na `3333` (TCP, ou QUIC em UDP na mesma porta), o painel fica na
  `4456`, e as outras rigs alcançam o receptor de replay de auditoria na `4457`.

## Primeiros passos

1. Instale o pacote da sua máquina: [Linux](docs/pt-BR/linux.md) ou [Windows](docs/pt-BR/windows.md).
2. Abra o painel e conclua a **Instalação**: endereço de pagamento, nó e chave de escrow. Cada
   passo está no [guia de instalação](docs/pt-BR/setup.md).
3. Aponte as rigs para ele: pool `stratum+tcp://IP-DO-STRATUM:3333`, usuário
   `SEU-ENDERECO.NOME-DA-RIG`. [Conectar as rigs](docs/pt-BR/setup.md#conectar-as-rigs).

## Documentação

| Assunto | English | Português |
| --- | --- | --- |
| Linux (servidor, tarball, app desktop) | [linux.md](docs/en/linux.md) | [linux.md](docs/pt-BR/linux.md) |
| Windows | [windows.md](docs/en/windows.md) | [windows.md](docs/pt-BR/windows.md) |
| Instalação, chave de escrow, rigs, problemas | [setup.md](docs/en/setup.md) | [setup.md](docs/pt-BR/setup.md) |

## Licença

Uso livre para operar as suas próprias rigs; não é código aberto. Veja [LICENSE](LICENSE). Os
componentes de terceiros mantêm as próprias licenças: [NOTICE](NOTICE).
