# Changelog

What changed in each version of FCKHASH STRATUM, newest first.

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
