# broker-releases

Public installers and compiled releases for the private source repository
[`kaminsoft/broker`](https://github.com/kaminsoft/broker).

## Install

Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/kaminsoft/broker-releases/main/deploy/install.sh | sudo bash
```

macOS:

```bash
curl -fsSL https://raw.githubusercontent.com/kaminsoft/broker-releases/main/deploy/install.sh | bash
```

Windows Server, PowerShell as Administrator:

```powershell
irm https://raw.githubusercontent.com/kaminsoft/broker-releases/main/deploy/install.ps1 | iex
```

Installers download the matching prebuilt binary from this repository's latest
release. No source checkout or GitHub credentials are needed on the server.
