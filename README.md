# FCKHASH STRATUM

**English** · [Português (Brasil)](README.pt-BR.md)

A private stratum server for Keryx. You run it on your own machine, next to your own node, and
point your own rigs at it. It is not a pool: there is one owner, one payout address, and every
block goes to it.

[![release](https://img.shields.io/badge/release-0.1.0-beta.4-c2410c)](https://github.com/fearke85/fckhash-stratum/releases/tag/v0.1.0-beta.4)
![Linux](https://img.shields.io/badge/Linux-glibc%202.35%2B-3a9a3a)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-3a9a3a)

> [!WARNING]
> **0.1.0-beta.4 is a test pre-release.** Run it beside your current setup first, with a few rigs,
> and keep your escrow key backed up. Report problems in
> [Issues](https://github.com/fearke85/fckhash-stratum/issues).

## What it does

- **Mines on your own node.** Your rigs get work from your node and their blocks are submitted
  straight to it. A second node can take over when the first one drops.
- **Protects your address from AI-request strikes.** A rig is only sent work for a tier after it
  proves it can answer that tier's requests. While no rig can answer, nothing is announced for
  that tier.
- **Covers an absent rig.** Another rig with the same card can answer an audit for a rig that went
  offline.
- **Claims your escrow.** Optionally gathers matured escrow outputs into batches and sends them to
  your payout address.
- **Shows it all in a panel**, in English and Portuguese: rigs, blocks, the live map of links,
  inference requests and audits, escrow and claim batches, logs, and a step-by-step setup.

## Download: 0.1.0-beta.4 (2026-12-26)

| Platform | File | What it is | Guide |
| --- | --- | --- | --- |
| Linux server | [fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb) | systemd service, panel in the browser | [Linux](docs/en/linux.md) |
| Linux server | [fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz) | the server and its install script, any distribution | [Linux](docs/en/linux.md#any-distribution-tarball) |
| Linux desktop | [fckhash-stratum-app_0.1.0-beta.4_amd64.deb](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-stratum-app_0.1.0-beta.4_amd64.deb) | the panel as an app, server inside | [Linux](docs/en/linux.md#desktop-app) |
| Windows | [fckhash-stratum-app_0.1.0-beta.4_x64-setup.exe](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-stratum-app_0.1.0-beta.4_x64-setup.exe) | the panel as an app, server inside | [Windows](docs/en/windows.md) |

What changed: [CHANGELOG](CHANGELOG.md). Checksums are on the
[release page](https://github.com/fearke85/fckhash-stratum/releases/tag/v0.1.0-beta.4).

## Requirements

- **A Keryx node you run**, keryx-node 1.7.0 or newer, synced, with its RPC port (`16110` by default) reachable from the
  stratum. Most setups run both on the same machine.
- **Rigs on [FCKHash 1.6.3](https://github.com/fearke85/fckhash-miner/releases/tag/v1.6.3) or newer.** Older miners connect but are turned away: they cannot show
  that they answer AI requests.
- **Linux** x86_64 with glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+), or **Windows** 10 / 11
  x64.
- **Ports:** rigs connect on `3333` (TCP, or QUIC over UDP on the same port), the panel is on
  `4456`, and other rigs reach the audit replay receiver on `4457`.

## Getting started

1. Install the package for your machine: [Linux](docs/en/linux.md) or [Windows](docs/en/windows.md).
2. Open the panel and finish the **Setup**: your payout address, your node, and your escrow key.
   Every step is in the [setup guide](docs/en/setup.md).
3. Point your rigs at it: pool `stratum+tcp://STRATUM-IP:3333`, user `YOUR-PAYOUT-ADDRESS.RIG-NAME`.
   [Connecting rigs](docs/en/setup.md#connecting-rigs).

## Documentation

| Topic | English | Português |
| --- | --- | --- |
| Linux (server, tarball, desktop app) | [linux.md](docs/en/linux.md) | [linux.md](docs/pt-BR/linux.md) |
| Windows | [windows.md](docs/en/windows.md) | [windows.md](docs/pt-BR/windows.md) |
| Setup, escrow key, rigs, problems | [setup.md](docs/en/setup.md) | [setup.md](docs/pt-BR/setup.md) |

## License

Free to use for operating your own rigs; not open source. See [LICENSE](LICENSE). Third-party
components keep their own licenses: [NOTICE](NOTICE).
