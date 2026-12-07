# Security & Release Verification Policy

Vampire Suite releases are delivered exclusively as signed/checksum-verified Windows installers.

## Official Release Checksums

| Version | Installer File | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| **`v12.7.1-rc.1`** | `Vampire_Suite_12.7.1-rc.1_x64-setup.exe` | `10 894 336` bytes | `1d0c04ad3fa3a45aeca22a7259327f2607d6b7cd03df694fd37ed700a3fca1bc` |
| `v12.7.0-rc.1` | `Vampire_Suite_12.7.0-rc.1_x64-setup.exe` | `10 736 640` bytes | `eee3b8375aa696cc73b200b7dba8dbe239601c4f617b573dd4049b76eff0c76d` |
| `v12.6.1-rc.1` | `Vampire_Suite_12.6.1-rc.1_x64-setup.exe` | `10 703 872` bytes | `d9eaf9f2878728103fb721c6085bdff9d700007aa68c987028fb749fcd742e83` |

### How to Verify Your Installer (PowerShell)

```powershell
Get-FileHash .\Vampire_Suite_12.7.1-rc.1_x64-setup.exe -Algorithm SHA256
```

Make sure the printed hash matches `1D0C04AD3FA3A45AECA22A7259327F2607D6B7CD03DF694FD37ED700A3FCA1BC` before running setup.

## Reporting a Bug or Vulnerability

Please report bugs or security concerns privately or via [GitHub Issues](../../issues) without publishing sensitive account tokens or personal session files.
