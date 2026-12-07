# SayMute

SayMute transcribes your live calls on your computer and shows suggested answers on your screen only, with your audio kept local.

This repository hosts the **public download builds** for SayMute. The application source code is maintained privately.

## Downloads

Get the latest version from the [Releases](https://github.com/SayMute/saymute-releases/releases/latest) page.

| Platform | File |
|---|---|
| macOS (Apple Silicon, arm64) | `SayMute_0.1.1_aarch64.dmg` |
| Windows (installer) | `SayMute_0.1.1_x64-setup.exe` |

Each release also includes `SHA256SUMS.txt` so you can verify your download.

## Verify your download

macOS or Linux:
```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

Windows (PowerShell):
```powershell
Get-FileHash .\SayMute_0.1.0_x64-setup.exe -Algorithm SHA256
```
Compare the output with the matching line in `SHA256SUMS.txt`.

## Installing

Builds are not yet code-signed or notarized, so your OS will warn you on first launch.

**macOS**
1. Open the `.dmg` and drag SayMute to Applications.
2. Launch it. If macOS blocks it, open **System Settings > Privacy & Security**, scroll to the SayMute message, and click **Open Anyway**.

**Windows**
1. Run the `.exe`.
2. If SmartScreen appears, click **More info > Run anyway**.

SayMute asks for microphone access on first use. Allow it, or the app cannot capture audio.

## Support

Report bugs or request features in [Issues](https://github.com/SayMute/saymute-releases/issues).

## Release notes

Each release lists its changes on the [Releases](https://github.com/SayMute/saymute-releases/releases) page.
