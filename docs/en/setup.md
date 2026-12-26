# Setup, rigs and problems

**English** · [Português (Brasil)](../pt-BR/setup.md)

## Open the panel

- **Server .deb or tarball:** open `http://STRATUM-IP:4456` in a browser. The first page asks for
  the panel token the install printed (see [Linux](linux.md#server-deb) to read it again).
- **Desktop app (Linux or Windows):** the app opens the panel itself.

A new install starts in **setup mode**: the panel works and mining is off until you apply a
configuration.

## The setup page

Open **Settings → Setup**. Four steps:

1. **Address and node.**
   - **Payout address:** your `keryx:` address. Blocks pay it, and your rigs must log in with it.
   - **Node:** your node, `host:port` (default `127.0.0.1:16110`). Add a second node if you have
     one: it takes over when the first one drops.
2. **Network and panel.**
   - **Rig listener:** where rigs connect (default `0.0.0.0:3333`).
   - **Rig secret:** optional. When set, rigs must send it as their password.
   - **Panel address:** `127.0.0.1:4456` keeps the panel on this machine; `0.0.0.0:4456` opens it
     to your network, and then it needs a **panel token**.
3. **Escrow.** See [the escrow key](#the-escrow-key) below.
4. **Apply.** **Save and apply** writes the configuration and restarts the server with it.

## The escrow key

Your address answers Keryx AI requests with an escrow key that lives on the stratum. To create it
and link it to your wallet:

1. Click **Generate escrow key**. The page shows its public key.
2. In your Keryx wallet, open **Authorise a miner** and paste that public key.
3. The wallet returns a certificate of 128 hex characters. Paste it on the setup page and click
   **Save cert**. The page says whether it matches your address and key.

Two options on the same step:

- **Announcement follows the rigs:** with a certificate saved, your blocks carry the escrow key
  only while a rig that passed its check is mining. That is what makes your address answer AI
  requests, and keeps it from being announced when no rig can answer.
- **Run the escrow claimer:** gathers your matured escrow into batches and sends it to your
  payout address. It signs and sends real transactions.

**Back up the escrow key.** It cannot be made again, and a new key cannot open audits the old one
signed. It is in the `escrow` folder of the data folder:

| Install | Data folder |
| --- | --- |
| Server .deb, tarball | `/var/lib/fckhash-keryx-stratum` |
| Desktop app, Linux | `~/.local/share/fckhash-keryx-stratum` |
| Desktop app, Windows | `%APPDATA%\fckhash-keryx-stratum` |

## Connecting rigs

Rigs need **[FCKHash 1.6.3](https://github.com/fearke85/fckhash-miner/releases/tag/v1.6.3) or newer**. In each rig:

| Setting | Value |
| --- | --- |
| Pool | `stratum+tcp://STRATUM-IP:3333` |
| Wallet / user | `YOUR-PAYOUT-ADDRESS.RIG-NAME` |
| Password | the rig secret, or anything when none is set |

When a rig connects, the stratum first checks that it can answer the AI requests of each tier it
mines, using its own cards. This takes a few seconds per tier, and up to 40 seconds. Then the rig
starts mining. The **Map** and the rig list show it online, and a tier that failed its check is
marked as failed.

## Problems

| What you see | What to do |
| --- | --- |
| A rig connects and disconnects every few seconds | The miner is too old or failed the check on every tier. Update it to FCKHash 1.6.3 or newer. The **Logs** page (or the service journal) says why the rig was dropped. |
| The panel says *waiting for the node link* | The node is not reachable at the address in step 1, not synced yet, or older than keryx-node 1.7.0. Check its RPC port (`16110`). |
| The panel asks for a token or says *token required* | Enter the panel token (**Settings**). On the server .deb it is in `stratum.env`. |
| Rigs on other machines cannot connect | Open ports `3333` (TCP, and UDP when a rig uses QUIC) and `4457` in the firewall of the stratum machine. |
| Apply did not restart the server | Restart it: `sudo systemctl restart fckhash-keryx-stratum`, or close and reopen the desktop app. |

Still stuck? Open an [issue](https://github.com/fearke85/fckhash-stratum/issues) with the version,
your platform, and the **Logs** page around the problem.
