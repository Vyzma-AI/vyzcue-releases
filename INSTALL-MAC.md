# Install Vyzcue (formerly Meeting Noter) on a Mac

Takes about 2 minutes. You need macOS 13 Ventura or later.

## 1. Download

- **Apple Silicon (M1, M2, M3, M4):** [Vyzcue-arm64.dmg](https://cue.vyzma.ai/download/mac)
- **Intel Mac:** [Vyzcue-x64.dmg](https://cue.vyzma.ai/download/mac-intel)

Not sure which? Apple menu → About This Mac. "Chip: Apple M…" means Apple Silicon.

## 2. Install

Open the DMG and drag **Vyzcue** into **Applications**.

## 3. Open it the first time

Vyzcue is free and isn't notarized by Apple yet, so macOS asks you to confirm once.

1. Open **Vyzcue** from Applications. macOS says it can't verify the app (on macOS 15: *"Apple could not verify Vyzcue is free of malware"*). Click **Done** or **OK**, not Move to Trash.
2. Open **System Settings → Privacy & Security**. Scroll down to the Security section.
3. Next to *"Vyzcue was blocked to protect your Mac"*, click **Open Anyway**. Confirm with your password or Touch ID, then click **Open Anyway** again.

That's it. From now on it opens like any other app.

> On macOS 15 Sequoia and later, right-click → Open no longer skips this warning. Use the steps above.
>
> Don't see Open Anyway? It only shows for about an hour after step 1. Open the app again, then go back to Privacy & Security.

## 4. Allow what it asks for

- **Microphone:** to hear you. Click Allow.
- **Screen & System Audio Recording:** to hear the other people on the call. Vyzcue records audio only, never your screen. If you skipped it: System Settings → Privacy & Security → Screen & System Audio Recording → turn on Vyzcue, then quit and reopen it.
- **Keychain ("meeting-noter Safe Storage"):** your API keys are locked in your Mac's keychain. Enter your Mac password and click **Always Allow**.

## 5. Add your two keys

The setup screen walks you through it, with a Test button for each:

- **Deepgram** (speech to text). New accounts get free starting credit.
- **Claude** (Anthropic) for notes and coaching. Needs a few dollars of prepaid credit.

Keys stay on your Mac. You pay the providers directly, usually a few cents a meeting.

## Updating

Settings → About & updates → **Check for updates**. When a new version is out, click **Download update**, open the DMG and drag Vyzcue into Applications, choosing Replace. Your meetings and keys stay.

After an update macOS sees a "new" app, so:
- If it asks for the keychain again, enter your password and click **Always Allow**.
- If the other people on calls stop being recorded, go to System Settings → Privacy & Security → Screen & System Audio Recording, turn Vyzcue off and on again, then reopen it. Do the same under Microphone if your own voice is missing.

## Still stuck?

If macOS says the app *"is damaged"*, delete it, download the DMG again and reinstall. If it still says that, open Terminal and run:

```
xattr -dr com.apple.quarantine "/Applications/Vyzcue.app"
```

Then open the app again.
