# Windows

**English** · [Português (Brasil)](../pt-BR/windows.md)

Windows 10 or 11, x64. The installer puts in the **FCKHASH STRATUM** app, with the server inside.

## Install

1. Download
   [fckhash-stratum-app_0.1.0-beta.2_x64-setup.exe](https://github.com/fearke85/fckhash-stratum/releases/download/v0.1.0-beta.2/fckhash-stratum-app_0.1.0-beta.2_x64-setup.exe).
2. Run it. Windows may show **Windows protected your PC**, since this test build is not signed:
   click **More info**, then **Run anyway**.
3. The installer is for your user and needs no administrator rights. It installs the WebView2
   runtime when Windows lacks it.

## First start

Open **FCKHASH STRATUM** from the Start menu and follow the [setup guide](setup.md). The app runs
the server while its window is open and stops it when you close it. The first time the server
listens, Windows Firewall asks whether to allow it: allow **private networks**, so your rigs can
reach ports `3333` (TCP, and UDP when a rig uses QUIC) and `4457`.

Your data (configuration, escrow key, history) lives in
`%APPDATA%\fckhash-keryx-stratum`. Back up the `escrow` folder.

## Update and remove

Run the new installer over the old one; your data stays. To remove, use **Settings → Apps**. The
data folder is kept: delete it yourself once you no longer need the escrow key.
