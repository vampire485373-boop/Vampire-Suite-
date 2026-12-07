# Security & Release Verification Policy

Vampire Suite releases are delivered exclusively as signed/checksum-verified Windows installers.

## Official Release Checksums

| Version | Installer File | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **`v12.7.0-rc.1`** | `Vampire_Suite_12.7.0-rc.1_x64-setup.exe` | `10 736 640` bytes | `eee3b8375aa696cc73b200b7dba8dbe239601c4f617b573dd4049b76eff0c76d` |
| `v12.6.1-rc.1` | `Vampire_Suite_12.6.1-rc.1_x64-setup.exe` | `10 703 872` bytes | `d9eaf9f2878728103fb721c6085bdff9d700007aa68c987028fb749fcd742e83` |

### How to Verify Your Installer (PowerShell)

```powershell
Get-FileHash .\Vampire_Suite_12.7.0-rc.1_x64-setup.exe -Algorithm SHA256
```

Make sure the printed hash matches `EEE3B8375AA696CC73B200B7DBA8DBE239601C4F617B573DD4049B76EFF0C76D` before running setup.

## Reporting a Bug or Vulnerability

Please report bugs or security concerns privately or via [GitHub Issues](../../issues) without publishing sensitive account tokens or personal session files.
