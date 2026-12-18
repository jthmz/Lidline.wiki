## What changes when you enable the mode?

After your confirmation, macOS asks for administrator approval. The [installer](https://github.com/jthmz/Lidline/blob/main/Power/install.in) installs a root-owned launch daemon at `/Library/LaunchDaemons/app.lidline.power.plist`. It affects all users and runs independently of the dashboard. It can resume after a restart. Apps and login sessions still have their own startup requirements.

| Reading | Helper action |
| --- | --- |
| Charger connected, internal battery 15–100% | Prevent system sleep. This also affects manual sleep with the lid open. |
| Closing the lid while active | Ask macOS to sleep displays once. External displays can go dark too. |
| Battery power, charge below 15%, missing or invalid battery reading | Clear the sleep override. macOS decides when to sleep. |
| Power restored at 15% or higher | Resume when the Mac is awake and the helper can run. Open the lid to wake it if necessary. |

The [monitor](https://github.com/jthmz/Lidline/blob/main/Power/monitor.sh) polls about every three seconds and periodically rechecks the system setting. A crash, shutdown or power transition can delay restoration. Avoid combining sleep utilities. Keep screen locking on and [leave the vents clear](https://support.apple.com/en-us/102336). **Disable the mode before packing the Mac.**

## What leaves the computer?

The Mac helper reads local power and lid state. It has no network client, telemetry or simulated input. macOS handles the administrator password. Lidline does not enable Remote Login.

The optional Windows companion starts a loopback web server and checks two local ports for Ollama model names. Your SSH connection carries those requests to the Macs. The companion records completion of setup under `%LOCALAPPDATA%\Lidline\welcome.done`. It never needs the SSH password.

[Remove the helper](https://github.com/jthmz/Lidline/wiki/Recovery) · [Read the source](https://github.com/jthmz/Lidline/tree/main/Power)
