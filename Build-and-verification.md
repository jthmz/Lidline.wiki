## Verify a download

Download the file and `SHA256SUMS.txt` from [the same release](https://github.com/jthmz/Lidline/releases/tag/v0.1.0-preview.1). In Terminal, from the download folder, run the command for the file you picked.

```sh
shasum -a 256 Lidline-0.1.0-preview.1-macOS-arm64.dmg
```

On Windows, check the companion from PowerShell.

```powershell
Get-FileHash .\Lidline-0.1.0-preview.1-Windows-companion.zip -Algorithm SHA256
```

Compare all 64 hexadecimal characters with the matching line. Stop if they differ. The checksum detects file changes. It cannot establish developer identity. This preview uses ad hoc signing without [Apple notarization](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution).

## Build Preview 1 yourself

Use an Apple silicon Mac with macOS 13+, Xcode Command Line Tools and Python 3. Review [the tag](https://github.com/jthmz/Lidline/tree/v0.1.0-preview.1) before running the scripts.

```sh
git clone --depth 1 --branch v0.1.0-preview.1 https://github.com/jthmz/Lidline.git
cd Lidline
python3 Tests/check.py
bash build.sh
build/Lidline.app/Contents/MacOS/Lidline --smoke-test
bash Packaging/dmg.sh
open build/Lidline.app
```

The build creates an app, ZIP and disk image in `build/`. The smoke test opens the native interface without enabling the helper. To keep the app, copy it to Applications before removing the build folder.

## What the checks cover

- [Power tests](https://github.com/jthmz/Lidline/blob/main/Tests/check.py) simulate charger changes, lid closure, low battery, unreadable readings and shutdown.
- [The macOS build](https://github.com/jthmz/Lidline/actions/workflows/build.yml) compiles the app, verifies its ad hoc signature and exercises the UI.
- [Disk image checks](https://github.com/jthmz/Lidline/blob/main/Packaging/dmg.sh) mount the image read-only, check the Applications link and compare the packaged executable with the tested build.

A hosted runner cannot close a physical lid. Finish with the [one-minute check](https://github.com/jthmz/Lidline/wiki/First-run) on your own Mac.
