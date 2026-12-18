## From download to the first closed-lid check

Open **Apple menu → About This Mac**. Look for an Apple silicon chip and macOS 13 or newer. Connect a charger and open the lid. If you already run a different sleep override, turn it off using its own controls first.

### 1 · Install

Download the Mac DMG from [Preview 1](https://github.com/jthmz/Lidline/releases/tag/v0.1.0-preview.1). [Verify the checksum](https://github.com/jthmz/Lidline/wiki/Build-and-verification), open the image and drag **Lidline** onto **Applications**. Eject the disk image. Open the app from Applications. If you chose the ZIP, extract it and move the app to Applications instead.

The preview has an ad hoc signature and no Apple notarization. If macOS blocks it, [build from reviewed source](https://github.com/jthmz/Lidline/wiki/Build-and-verification) or wait for a notarized version. Keep Gatekeeper enabled.

### 2 · Enable

Open **Setup**. Confirm charger power and at least 15% charge. Enable **Closed-lid mode**. Confirm the change in Lidline, then use the macOS administrator prompt to authorize its system-wide helper. You can cancel if you only want to look around.

![Setup guide with sample data](https://raw.githubusercontent.com/jthmz/Lidline/main/Docs/guide.png)

### 3 · Check real work

1. Start a job you can observe from another device. For an Ollama server, send a short request while the lid is open to establish a baseline.
2. Check for **Awake on power**. Lock with **Control–Command–Q**. Close the lid and leave the charger connected.
3. Wait a minute. Request a new response or verify that the job has advanced. A cached page or an old chat transcript cannot confirm this.
4. Reopen the lid. With the Mac still open, unplug briefly and check that **Normal sleep** returns after the helper updates. Reconnect and check **Awake on power**.

Repeat after system updates. If a check fails, keep the lid open while you [troubleshoot](https://github.com/jthmz/Lidline/wiki/Recovery).

### 4 · Travel or update

Switch the mode **off** and approve removal before packing the Mac or replacing the app. Quitting the window leaves the helper installed. If you upgrade, enable the mode again in the new version to install its helper.
