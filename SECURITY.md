# Security & Release Verification Policy

Vampire Suite releases are delivered as checksum-verified binaries for Windows (`x64`) and Android (`ARM64`).  
Even though the project is **Closed Source**, every release includes reproducible integrity hashes, minimal OS permissions, and self-verification guides so you can confirm there is no malware before running anything.

---

## 1. Official Release Checksums & VirusTotal

| Platform & Version | File | Size | SHA-256 | VirusTotal |
| :--- | :--- | :--- | :--- | :--- |
| **Windows `v14.4.1-rc.1`** | `Vampire_Suite_14.4.1-rc.1_x64-setup.exe` | `15 271 424` bytes | `e2ea3ada1015e74c32f180e2e749d412e539dd04102f7f2abc2f714902182d4c` | [Check on VirusTotal](https://www.virustotal.com/gui/file/e2ea3ada1015e74c32f180e2e749d412e539dd04102f7f2abc2f714902182d4c) |
| Windows `v14.4.0-rc.1` | `Vampire_Suite_14.4.0-rc.1_x64-setup.exe` | `15 271 424` bytes | `3837509eced44f4ceeeaa90bbd5663870260aca7395aea8bc84f46ef683e198f` | [Check on VirusTotal](https://www.virustotal.com/gui/file/3837509eced44f4ceeeaa90bbd5663870260aca7395aea8bc84f46ef683e198f) |
| Windows `v14.3.1-rc.1` | `Vampire_Suite_14.3.1-rc.1_x64-setup.exe` | `15 291 392` bytes | `3d71a833170b6be76ac02106753d3f2b01ed07b1db474fe401ed19cda5ca51f9` | [Check on VirusTotal](https://www.virustotal.com/gui/file/3d71a833170b6be76ac02106753d3f2b01ed07b1db474fe401ed19cda5ca51f9) |
| Windows `v14.3.0-rc.1` | `Vampire_Suite_14.3.0-rc.1_x64-setup.exe` | `15 246 336` bytes | `a071907a3d5432b4194626fb19f047f26239323450b646f378cb0b1858a0f74d` | [Check on VirusTotal](https://www.virustotal.com/gui/file/a071907a3d5432b4194626fb19f047f26239323450b646f378cb0b1858a0f74d) |
| Windows `v14.2.0-rc.1` | `Vampire_Suite_14.2.0-rc.1_x64-setup.exe` | `12 198 912` bytes | `6a198c47ebeeddff1d3a02cfd4e6517088bfb48140a67a5a7765730577d09795` | [Check on VirusTotal](https://www.virustotal.com/gui/file/6a198c47ebeeddff1d3a02cfd4e6517088bfb48140a67a5a7765730577d09795) |
| **Android `v14.0.0-rc.1`** | `Vampire_Suite_14.0.0-rc.1_Android_arm64.apk` | `18 481 321` bytes | `391e7fa4f3b1ea88d1b0ebc13010453be9abbd63ccfc57cc8625e2584ebb8b32` | [Check on VirusTotal](https://www.virustotal.com/gui/file/391e7fa4f3b1ea88d1b0ebc13010453be9abbd63ccfc57cc8625e2584ebb8b32) |
| Windows `v14.1.0-rc.1` | `Vampire_Suite_14.1.0-rc.1_x64-setup.exe` | `12 226 560` bytes | `cbbf96135a6bfc7ce0a5613c8a1196fad112573a3d8750c157470c22591e44d0` | [Check on VirusTotal](https://www.virustotal.com/gui/file/cbbf96135a6bfc7ce0a5613c8a1196fad112573a3d8750c157470c22591e44d0) |
| Windows `v14.0.0-rc.1` | `Vampire_Suite_14.0.0-rc.1_x64-setup.exe` | `11 980 800` bytes | `0167f09e9900cf140b6d3e8bd973ace6b46dc40b6f327a8d0a537c1ca83fe5d9` | [Check on VirusTotal](https://www.virustotal.com/gui/file/0167f09e9900cf140b6d3e8bd973ace6b46dc40b6f327a8d0a537c1ca83fe5d9) |
| Windows `v13.3.0-rc.1` | `Vampire_Suite_13.3.0-rc.1_x64-setup.exe` | `11 916 288` bytes | `fdce8a4121c00c516bac2534b55ddb8ec312ae0fb5a1f59b1e6d4a7a06fb9c68` | [Check on VirusTotal](https://www.virustotal.com/gui/file/fdce8a4121c00c516bac2534b55ddb8ec312ae0fb5a1f59b1e6d4a7a06fb9c68) |
| **Android `v13.3.0-rc.1`** | `Vampire_Suite_13.3.0-rc.1_Android_arm64.apk` | `18 288 809` bytes | `ba578086b2d7cda258fbdfdfef23a8c14e5c056ec99513cf21202d936ef7053b` | [Check on VirusTotal](https://www.virustotal.com/gui/file/ba578086b2d7cda258fbdfdfef23a8c14e5c056ec99513cf21202d936ef7053b) |
| Windows `v13.2.1-rc.1` | `Vampire_Suite_13.2.1-rc.1_x64-setup.exe` | `11 701 248` bytes | `6580999fb578c2140b9b977419037a80a81589144421dcdf7c638417a0f47071` | [Check on VirusTotal](https://www.virustotal.com/gui/file/6580999fb578c2140b9b977419037a80a81589144421dcdf7c638417a0f47071) |
| **Android `v13.2.0-rc.1`** | `Vampire_Suite_13.2.0-rc.1_Android_arm64.apk` | `17 084 585` bytes | `6cd1cbf2f1d6e4bdac586108befc4de69e61bc18c81f46eae6b4b6315819eb84` | [Check on VirusTotal](https://www.virustotal.com/gui/file/6cd1cbf2f1d6e4bdac586108befc4de69e61bc18c81f46eae6b4b6315819eb84) |
| Windows `v13.2.0-rc.1` | `Vampire_Suite_13.2.0-rc.1_x64-setup.exe` | `11 441 152` bytes | `ca7e1b507332a9081882f3e63e625f58d786191a3383c7fc3dd009ad7d09c54f` | [Check on VirusTotal](https://www.virustotal.com/gui/file/ca7e1b507332a9081882f3e63e625f58d786191a3383c7fc3dd009ad7d09c54f) |
| Windows `v13.1.1-rc.1` | `Vampire_Suite_13.1.1-rc.1_x64-setup.exe` | `11 440 128` bytes | `3711bd1254f456a6b1b194ff16868454288b85bcf111ce97e15c74ff294445a9` | [Check on VirusTotal](https://www.virustotal.com/gui/file/3711bd1254f456a6b1b194ff16868454288b85bcf111ce97e15c74ff294445a9) |
| Android `v13.1.1-rc.1` | `Vampire_Suite_13.1.1-rc.1_Android_arm64.apk` | `17 072 297` bytes | `947f432d2cb324be239f09b84cfdadcdb88d52fa7b58b642ada5d1b4e600939b` | [Check on VirusTotal](https://www.virustotal.com/gui/file/947f432d2cb324be239f09b84cfdadcdb88d52fa7b58b642ada5d1b4e600939b) |
| Windows `v13.0.0-rc.1` | `Vampire_Suite_13.0.0-rc.1_x64-setup.exe` | `11 458 560` bytes | `53ecb798dca9f859fafe688a15cddf93231f1f8bccf41c910cc54396ad0ca3c6` | [Check on VirusTotal](https://www.virustotal.com/gui/file/53ecb798dca9f859fafe688a15cddf93231f1f8bccf41c910cc54396ad0ca3c6) |
| Android `v13.0.0-rc.1` | `Vampire_Suite_13.0.0-rc.1_Android_arm64.apk` | `16 949 417` bytes | `63ddc69feca98d011e44362ab9ac2970a3ac8be135eeb903ddbf34aa31501587` | [Check on VirusTotal](https://www.virustotal.com/gui/file/63ddc69feca98d011e44362ab9ac2970a3ac8be135eeb903ddbf34aa31501587) |
| Windows `v12.9.2-rc.1` | `Vampire_Suite_12.9.2-rc.1_x64-setup.exe` | `11 194 880` bytes | `03264a92a46fd383676ccc511c249ff1f66fab1b83223a557b3147f1d9e09bab` | [Check on VirusTotal](https://www.virustotal.com/gui/file/03264a92a46fd383676ccc511c249ff1f66fab1b83223a557b3147f1d9e09bab) |
| Android `v12.9.2-rc.1` | `Vampire_Suite_12.9.2-rc.1_Android_arm64.apk` | `16 121 158` bytes | `0c4617bcbb1b3bff557e665910ea8b5c5a5d453667cbd1ae5c3dad054397852e` | [Check on VirusTotal](https://www.virustotal.com/gui/file/0c4617bcbb1b3bff557e665910ea8b5c5a5d453667cbd1ae5c3dad054397852e) |
| Windows `v12.9.1-rc.1` | `Vampire_Suite_12.9.1-rc.1_x64-setup.exe` | `11 174 400` bytes | `012478fb25f81daea229c6d6d63ff7f4266a6c2cf0888cf4870f6829e1202cc0` | [Check on VirusTotal](https://www.virustotal.com/gui/file/012478fb25f81daea229c6d6d63ff7f4266a6c2cf0888cf4870f6829e1202cc0) |
| Android `v12.9.1-rc.1` | `Vampire_Suite_12.9.1-rc.1_Android_arm64.apk` | `16 072 006` bytes | `273efedc9989d153543d7c4706fc81757cbe561ce96c6a38bb62c8ed09b8ca19` | [Check on VirusTotal](https://www.virustotal.com/gui/file/273efedc9989d153543d7c4706fc81757cbe561ce96c6a38bb62c8ed09b8ca19) |
| Windows `v12.9.0-rc.1` | `Vampire_Suite_12.9.0-rc.1_x64-setup.exe` | `11 169 280` bytes | `f3c404c9fe4cb0932959bfcfe880b66feccd342decc13860edd9ce1270e9be99` | [Check on VirusTotal](https://www.virustotal.com/gui/file/f3c404c9fe4cb0932959bfcfe880b66feccd342decc13860edd9ce1270e9be99) |
| Android `v12.9.0-rc.1` | `Vampire_Suite_12.9.0-rc.1_Android_arm64.apk` | `16 067 910` bytes | `b4a1b2e432096c66018ebccf71aa2bc2f6ebbddf178bbeffa64a6a5b9f706084` | [Check on VirusTotal](https://www.virustotal.com/gui/file/b4a1b2e432096c66018ebccf71aa2bc2f6ebbddf178bbeffa64a6a5b9f706084) |
| Windows `v12.8.0-rc.1` | `Vampire_Suite_12.8.0-rc.1_x64-setup.exe` | `10 890 752` bytes | `efbaff7d8910dd6e5a86f2784d6cd054a771213cd610bd50820fe53f27906ee5` | [Check on VirusTotal](https://www.virustotal.com/gui/file/efbaff7d8910dd6e5a86f2784d6cd054a771213cd610bd50820fe53f27906ee5) |
| Android `v12.8.0-rc.1` | `Vampire_Suite_12.8.0-rc.1_Android_arm64.apk` | `15 379 782` bytes | `c594d2aec734a816208083c23919bed179f783b68ed338d6dd45c513a628a341` | [Check on VirusTotal](https://www.virustotal.com/gui/file/c594d2aec734a816208083c23919bed179f783b68ed338d6dd45c513a628a341) |
| Windows `v12.7.1-rc.1` | `Vampire_Suite_12.7.1-rc.1_x64-setup.exe` | `10 894 336` bytes | `1d0c04ad3fa3a45aeca22a7259327f2607d6b7cd03df694fd37ed700a3fca1bc` | — |
| Windows `v12.7.0-rc.1` | `Vampire_Suite_12.7.0-rc.1_x64-setup.exe` | `10 736 640` bytes | `eee3b8375aa696cc73b200b7dba8dbe239601c4f617b573dd4049b76eff0c76d` | — |

### Local Antivirus Scan (Verified on Release Build)
- **Microsoft Defender (`MpCmdRun.exe -Scan -ScanType 3`):**
  - `Vampire_Suite_14.4.1-rc.1_x64-setup.exe` — `found no threats` (exit code `0`)
  - `Vampire_Suite_14.0.0-rc.1_Android_arm64.apk` — `found no threats` (exit code `0`)

---

## 2. How to Verify Your Downloaded File Yourself

### Windows (`x64-setup.exe`)
1. Verify the SHA-256 checksum in PowerShell:
   ```powershell
   Get-FileHash .\Vampire_Suite_14.4.0-rc.1_x64-setup.exe -Algorithm SHA256
   ```
   Confirm the hash matches `3837509ECED44F4CEEEAA90BBD5663870260ACA7395AEA8BC84F46EF683E198F`.
2. Scan the downloaded file locally with Microsoft Defender:
   ```powershell
   Start-MpScan -ScanType CustomScan -ScanPath .\Vampire_Suite_13.2.1-rc.1_x64-setup.exe
   ```
3. You can also upload the file directly to [VirusTotal](https://www.virustotal.com/) to verify across 70+ engines.

### Why Does Windows SmartScreen Sometimes Warn on `.exe`?
- **No paid EV Code Signing certificate:** Microsoft SmartScreen flags almost every newly built independent `.exe` without a \$400+/year commercial EV certificate until it builds download reputation.
- **Self-extracting gzip installer:** `Vampire_Suite_*_x64-setup.exe` is a compact single-file Rust installer that unpacks the desktop app to `%LOCALAPPDATA%\Vampire`. Some heuristic scanners flag packed installers generically by structure — which is why verifying SHA-256 and checking VirusTotal behavior/sandbox reports is always recommended.

---

## 3. Android APK Permissions & Certificate Transparency

### Signing Certificate (`apksigner verify`)
- **DN:** `CN=Vampire Suite, O=Vampire Studio, L=Moscow, C=RU`
- **Certificate SHA-256:** `9dfa075c7db2b92f3e56a3f05d90fbc3e7efbc79b003e391688a9248c28dd55b`

### Declared Permissions (`aapt2 dump permissions`)
```text
package: com.vampire.suite
uses-permission: name='android.permission.INTERNET'
uses-permission: name='android.permission.FOREGROUND_SERVICE'
uses-permission: name='android.permission.FOREGROUND_SERVICE_DATA_SYNC'
uses-permission: name='android.permission.WAKE_LOCK'
uses-permission: name='android.permission.POST_NOTIFICATIONS'
uses-permission: name='android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS'
permission: com.vampire.suite.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION
uses-permission: name='com.vampire.suite.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION'
```
- **Background KeepAlive only:** `FOREGROUND_SERVICE_DATA_SYNC`, `WAKE_LOCK`, `POST_NOTIFICATIONS`, and `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` keep Discord QR login & Gateway presence alive when minimized or locked without aggressive OS Doze throttling.
- **No `CAMERA`, `RECORD_AUDIO`, `READ_CONTACTS`, `READ_SMS`, `ACCESS_FINE_LOCATION`, or background storage access.**
- When you choose a wallpaper/video inside the app, Android's own system file picker grants temporary one-file access only to the item you tap.

---

## 4. Network & Data Handling Guarantees

- **Local secrets encryption:** Any optional user API keys (e.g., Booru / Cloud backup keys) are stored locally using **VSEC1 / HWID-bound authenticated encryption** inside your app data directory (`%LOCALAPPDATA%\Vampire` on Windows, private app sandbox on Android).
- **Zero telemetry / zero miners:** The client only connects to public media boards you query, the theme showcase service, your optional WebDAV/cloud sync, and local Discord IPC on Windows. You can audit active connections anytime on Windows:
  ```powershell
  Get-Process vampire-suite -ErrorAction SilentlyContinue | ForEach-Object {
    Get-NetTCPConnection -OwningProcess $_.Id -ErrorAction SilentlyContinue
  } | Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State
  ```

---

## Reporting a Bug or Security Concern

Please report bugs or security issues via [GitHub Issues](../../issues) without publishing sensitive account tokens or personal session files.
