## Check Ollama from a Windows PC

The companion is optional. It checks whether Ollama can list a model over a local SSH tunnel. The Mac app works independently.

### Start the dashboard

1. Use Python 3.10 or newer on Windows and check that `ssh -V` works in PowerShell.
2. Download **Lidline-0.1.0-preview.1-Windows-companion.zip** from [Preview 1](https://github.com/jthmz/Lidline/releases/tag/v0.1.0-preview.1) and choose **Extract All**.
3. Open Terminal in the folder containing `companion.py`. Run `python .\companion.py`. Keep this window open. Choose **Setup** in the dashboard.

### Connect a Mac

On your trusted network, start Ollama on the Mac. Confirm `ollama list` shows an installed model. For a new link, [enable Remote Login](https://support.apple.com/guide/mac-help/allow-a-remote-computer-to-access-your-mac-mchlp1066/mac) for the account you intend to use. Keep Ollama listening locally. No router port forwarding is needed.

In **Setup**, select **Mac 1** or **Mac 2** and enter the login shown by Remote Login, such as `alex@MacBook.local`. Check the command and run it in a separate PowerShell window. Lidline never runs SSH or saves passwords.

When SSH shows a new fingerprint, compare the matching key type on the Mac before accepting. For an ED25519 key, open Terminal on that Mac and run

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Stop if the fingerprints differ. Enter any login password only in the SSH terminal. A quiet terminal after sign-in is expected. Leave it open. Repeat in another window for a second Mac.

| Dashboard | Local endpoint | Destination on each Mac |
| --- | --- | --- |
| Mac 1 | `127.0.0.1:11435` | `127.0.0.1:11434` |
| Mac 2 | `127.0.0.1:11436` | `127.0.0.1:11434` |

### Read the result

**Available** means the local endpoint returned a model through `/api/tags`. It does not prove that inference works or that the lid is closed. Send a fresh request through your usual client for the [lid test](https://github.com/jthmz/Lidline/wiki/First-run).

**Model missing** means the list has no matching model. **No connection** means the check failed. Verify Ollama on the Mac, the tunnel window and the chosen port. An existing working tunnel needs no duplicate.

**Try Mac interface** shows simulated data. Choose **Back to live Macs** for actual checks.

To stop, press **Ctrl+C** in the tunnel windows you started and in the companion terminal. Disable Remote Login if you enabled it only for this test and no longer need it.
