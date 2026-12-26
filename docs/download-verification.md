# Verify an Alpagu download

The official current version is **v0.9.10**.

| Package | SHA-256 |
| --- | --- |
| `Alpagu-Setup-x64-v0.9.10.exe` | `6aaef9729363b60107e1744e7b072f5ac547cee6296814bc8751ceb1cf16b1f2` |
| `Alpagu-Portable-x64-v0.9.10.zip` | `cb8dbadacb2342107471129aabf7f321ca993e286c1437b3baf99f9ad6a51c48` |

Open PowerShell in the download directory and compute the checksum of the file you downloaded:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Alpagu-Setup-x64-v0.9.10.exe"
```

For the portable ZIP:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Alpagu-Portable-x64-v0.9.10.zip"
```

Compare the output, ignoring capitalization, with the corresponding value in the table or [official SHA256SUMS.txt](https://github.com/kerem12916-bot/alpagu/releases/download/v0.9.10/SHA256SUMS.txt). If the values do not match, discard the download and get the package again from the [official release](https://github.com/kerem12916-bot/alpagu/releases/tag/v0.9.10).

## Update signing and publisher signing

The built-in WinSparkle update mechanism verifies Ed25519 package signatures before installation. Published [signatures](https://github.com/kerem12916-bot/alpagu/releases/download/v0.9.10/signatures.json) and the [build manifest](https://github.com/kerem12916-bot/alpagu/releases/download/v0.9.10/release-manifest.json) identify the artifacts. The Alpagu-branded and Nisabion-named compatibility files have identical package bytes.

Windows Authenticode is not present on this release. As a result, Windows may warn that the publisher is unknown. An Ed25519 update signature is not equivalent to a Windows publisher certificate. Do not disable Windows protections or the application's update verification to work around a warning.

A matching checksum establishes that the downloaded bytes match the published package; it does not by itself establish that software is free of all defects or risks.
