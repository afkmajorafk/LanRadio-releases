# LanRadio

Peer-to-peer tactical push-to-talk radio for games over LAN or Radmin.

## Install

**Easiest, with no Windows warning:** open PowerShell, paste this line and press Enter:

```
[Net.ServicePointManager]::SecurityProtocol=3072; irm https://github.com/afkmajorafk/LanRadio-releases/releases/latest/download/install.ps1 | iex
```

It downloads the newest LanRadio, checks it against the publisher's signature, and opens the setup wizard.

**Or download the installer:** [LanRadio-Setup.exe](https://github.com/afkmajorafk/LanRadio-releases/releases/latest/download/LanRadio-Setup.exe). Windows may show *Windows protected your PC* because the exe is not code-signed: click **More info** then **Run anyway**.

Installed copies update themselves. Every release is signed, and LanRadio only installs updates signed with the publisher's key.
