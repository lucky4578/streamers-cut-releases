# Security

Download installers only from the [official releases](https://github.com/lucky4578/streamers-cut-releases/releases) or [official website](https://glstreamers.com).

## Verify the installer

Download `SHA256SUMS.txt` alongside the installer. In PowerShell, run

```powershell
Get-FileHash StreamersCut-Setup-2.1.0.exe -Algorithm SHA256
```

Compare the result with the checksum file. Do not run an installer if the values differ.

## Report an issue safely

For a suspected vulnerability, use GitHub's private vulnerability reporting if available. Otherwise open a minimal issue asking for a private contact channel. Do not post passwords, license codes, tokens, private logs or personal information publicly.
