# Linux

**English** · [Português (Brasil)](../pt-BR/linux.md)

Three packages, pick one per machine:

| You want | Package |
| --- | --- |
| A server that runs on its own, managed from a browser | [Server .deb](#server-deb) (Ubuntu / Debian) or the [tarball](#any-distribution-tarball) (any distribution with systemd) |
| A window on your desktop that starts and stops the server | [Desktop app](#desktop-app) |

The server .deb and the desktop app cannot be installed together: both run the same server on the
same ports.

Requirements: x86_64, glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+), and a synced Keryx node (keryx-node 1.7.0 or newer).

## Server .deb

```sh
wget https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb
sudo apt install ./fckhash-keryx-stratum_0.1.0-beta.4_amd64.deb
```

The install creates the `fckhash-keryx-stratum` service user and starts the service in **setup
mode**: the panel is up, mining is off. It prints the panel address and its token:

```
FCKHASH STRATUM is in setup mode. Open the panel to finish:
  http://192.0.2.10:4456
  panel token: 3f9c…
```

Open that address, enter the token, and follow the [setup guide](setup.md). **Save and apply**
restarts the service with your settings.

The token is in the configuration file if you lose it:

```sh
sudo grep STRATUM_PANEL_TOKEN /var/lib/fckhash-keryx-stratum/config/stratum.env
```

Day to day:

```sh
systemctl status fckhash-keryx-stratum
journalctl -u fckhash-keryx-stratum -f
sudo systemctl restart fckhash-keryx-stratum
```

**Update:** install the new .deb the same way. Your configuration, escrow key and history stay.

**Remove:** `sudo apt remove fckhash-keryx-stratum`. The data folder
`/var/lib/fckhash-keryx-stratum` is kept, even with `purge`: it holds your escrow key. Back it up
before you delete it.

## Any distribution (tarball)

```sh
wget https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz
tar -xzf fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu.tar.gz
cd fckhash-keryx-stratum-0.1.0-beta.4-x86_64-unknown-linux-gnu
sudo ./install.sh install --panel 0.0.0.0:4456
```

`install.sh` places the server in `/usr/local/bin`, writes
`/var/lib/fckhash-keryx-stratum/config/stratum.env`, and starts a systemd service in setup mode. A
panel open to the network gets a token, saved in that file as `STRATUM_PANEL_TOKEN`. Useful
options:

| Option | What it does |
| --- | --- |
| `--address keryx:...` | your payout address: skips setup mode |
| `--node host:port` | your node (default `127.0.0.1:16110`) |
| `--panel 127.0.0.1:4456` | keep the panel on this machine only |
| `--user` | install for your user, without root |
| `--yes` | never ask |

```sh
sudo ./install.sh status
sudo ./install.sh uninstall          # keeps the data folder
```

You can also run it by hand: `./fckhash-keryx-stratum --help`.

## Desktop app

```sh
wget https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.4/fckhash-stratum-app_0.1.0-beta.4_amd64.deb
sudo apt install ./fckhash-stratum-app_0.1.0-beta.4_amd64.deb
```

Open **FCKHASH STRATUM** from the app menu. The app starts the server on this machine when you
ask it to and stops it when you close the window. Its data folder is
`~/.local/share/fckhash-keryx-stratum`. It can also connect to a stratum running on another
machine (**Settings**, server address and token).

Next: [setup guide](setup.md).
