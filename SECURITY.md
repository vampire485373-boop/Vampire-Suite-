# Security & Release Verification Policy

Vampire Suite releases are delivered exclusively as signed/checksum-verified Windows installers.

## Official Release Checksums

| Version | Installer File | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **`v12.6.1-rc.1`** | `Vampire_Suite_12.6.1-rc.1_x64-setup.exe` | `10 703 872` bytes | `d9eaf9f2878728103fb721c6085bdff9d700007aa68c987028fb749fcd742e83` |

### How to Verify Your Installer (PowerShell)

```powershell
Get-FileHash .\Vampire_Suite_12.6.1-rc.1_x64-setup.exe -Algorithm SHA256
```

Make sure the printed hash matches `D9EAF9F2878728103FB721C6085BDFF9D700007AA68C987028FB749FCD742E83` before running setup.

## Reporting a Bug or Vulnerability

Please report bugs or security concerns privately or via [GitHub Issues](../../issues) without publishing sensitive account tokens or personal session files.
