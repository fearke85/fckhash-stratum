# Changelog

What changed in each version of FCKHASH STRATUM, newest first.

## 0.1.0-beta.4 (2026-12-26)

- **Required for the First Contact hard fork (H19)**, active since 2026-12-26 13:51 UTC. Earlier versions do
  not work after it.
- **Update the server and every rig together.** Rigs need
  [FCKHash 1.6.3](https://github.com/fearke85/fckhash-miner/releases/tag/v1.6.3) or newer: 1.6.2 connects to
  this server but never starts mining.
- **Your node must be keryx-node 1.7.0 or newer.**
- **AI requests on the new rules:** the server asks a rig for an answer only when the network picked your
  address, and requests with long prompts are answered.
- **All nine tiers of the fork are recognised.** Mining and AI answers were tested on tiers 0 and 2; tiers 1 and
  3 to 8 have not run on a card with this server yet.
- **Fixed: a proof or an answer lost in a short chain reorganisation.** An audit drawn again was answered with
  the earlier proof, which the network refuses and charges to your escrow. An answer that was ready and
  picked again could be left unsent.
- **Known limits:** the panel does not show the strikes counted since the fork, so an empty list does not mean there
  are none. An audit of a very long prompt can only be answered by the rig that answered the request, so keep
  that rig running. An audit left over from before the fork on the old tiers 5 and 6 may go to the wrong rig: those
  tiers changed number.

## 0.1.0-beta.3 (2026-12-13)

- **Fixed: a rig on QUIC that dropped stayed listed as online.** When a QUIC connection ended on
  its own (network drop, the miner restarting), the server kept the rig online and could keep asking
  it for work. It now leaves the list as soon as its connection ends.
- **Fixed: `sqlite: disk I/O error` on the Escrow page, or the server stopping at start.** It
  happened on servers run by systemd once many escrow outputs were waiting to be claimed. The
  service unit of the .deb and of the install script now gives the server its own private
  temporary folder.
- **Warning when the disk is nearly full.** The server logs a warning at start, and once an hour,
  when less than 2 GiB is free where its data lives. A full disk makes the database fail with
  the same `disk I/O error`.
- Database errors now say which one it was (a short code after the message), so a report can be
  diagnosed from the log alone.

## 0.1.0-beta.2 (2026-12-10)

- **QUIC on the rig port.** The server also listens for QUIC on the same address and port as TCP
  (UDP). Rigs that do not speak QUIC keep using `stratum+tcp`. `--no-quic` turns that listener off.
- **Tier declaration over QUIC.** A rig that sends its tiers before the authorization reply is
  still recorded, so the benchmark can start on that same connection.
- When a rig uses QUIC, open UDP `3333` in the firewall as well as TCP.

## 0.1.0-beta.1 (2026-12-09)

First test pre-release.

- **Private stratum for your own rigs and node.** Rigs mine on your node; their blocks are
  submitted straight to it, with a second node taking over when the first one drops.
- **Rigs are checked before they mine.** A rig gets work for a tier only after it shows it can
  answer that tier's AI requests on its own cards. Needs [FCKHash 1.4.3](https://github.com/fearke85/fckhash-miner/releases/tag/v1.4.3) or newer on the rigs.
- **Escrow key and certificate from the panel**, with automatic claims of matured escrow as an
  option.
- **Panel in English and Portuguese:** rigs, blocks, live map, inference and audits, escrow and
  claim batches, resources, logs and a step-by-step setup.
- **Packages:** Linux server (.deb and tarball with install script), Linux desktop app (.deb) and
  Windows installer.
