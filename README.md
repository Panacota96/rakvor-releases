# Rakvor releases

Installers of the Rakvor forensic tools for Windows 10 and 11. The source code is not in this repository.

**There are no downloads yet.** They will appear in [Releases](https://github.com/Panacota96/rakvor-releases/releases), one release per tool and version, for example `rv-hashinv-v0.7.0`.

## Check a download

Each release will include a `SHA256SUMS` file. Compare its value with the one of the file you downloaded:

```powershell
Get-FileHash .\<downloaded file> -Algorithm SHA256
```

The programs are signed by Rakvor. The signature chains to Rakvor's own root certificate, which Windows does not trust by default. Its SHA-256 fingerprint is:

```text
DC:9B:A1:A2:FC:D4:F0:63:3C:52:14:B7:CC:EB:25:BE:D8:F3:F7:D9:EB:AF:11:15:90:25:0C:BC:AA:83:DF:60
```

## Licence

The tools are published under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).

Copyright 2026 Rakvor.
