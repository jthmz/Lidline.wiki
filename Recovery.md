## Start with the lid open

Keep the Mac on your desk until you confirm that the sleep override is off. If a Mac already slept, opening the lid may be necessary to wake it.

| Symptom | What to check |
| --- | --- |
| macOS blocks the downloaded app | The preview lacks Developer ID signing and notarization. [Build locally](https://github.com/jthmz/Lidline/wiki/Build-and-verification) or wait for a notarized build. |
| Closed-lid mode is unavailable | Check for charger power, at least 15% charge and a valid battery reading. Disable conflicting sleep utilities through their own controls. |
| The app reports another override | Do not install a second helper. Identify the previous utility or background job and use its removal process first. |
| The Mac disappears when closed | Open it, confirm **Awake on power**, and check the same task while open. If only Ollama is unavailable, check the [tunnel and model](https://github.com/jthmz/Lidline/wiki/Windows-companion) separately. |
| Unplugging does not restore normal sleep | Reopen the lid, allow a few seconds and check the override. Another app may also be keeping the Mac awake. |

### Uninstall cleanly

1. Turn off **Closed-lid mode** in Lidline. Confirm **Remove helper** and approve in macOS.
2. Confirm the override cleared with `pmset -g`. Look for `SleepDisabled 0` if the field is present.
3. Quit Lidline, then move the app to the Trash. Deleting just the app leaves the launch daemon running.

### If you already deleted the app

You can reinstall the same version and switch the mode off. Alternatively, from the root of the [reviewed source checkout](https://github.com/jthmz/Lidline/wiki/Build-and-verification), inspect [Power/remove.sh](https://github.com/jthmz/Lidline/blob/main/Power/remove.sh) and run

```sh
sudo /bin/sh Power/remove.sh
pmset -g
```

The script removes only the matching Lidline helper. If the file is already missing, it exits without changing power settings. If the helper is gone, no other utility manages sleep and the override is still on, `sudo pmset -a disablesleep 0` clears it system-wide.

For a [bug report](https://github.com/jthmz/Lidline/issues), include macOS version, Mac chip, charge level, charger state and the exact status in Lidline. Remove usernames, network addresses and identifying logs before posting.
