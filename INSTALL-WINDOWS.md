# Install Vyzcue (formerly Meeting Noter) on Windows

Takes about 2 minutes. You need Windows 10 or 11, 64-bit.

## 1. Download

[Vyzcue-Setup.exe](https://cue.vyzma.ai/download/windows) (about 103 MB).

Your browser may say the file *"isn't commonly downloaded"*. That's because it's new, not because anything is wrong.

- **Edge:** click **…** next to the download → **Keep** → **Show more** → **Keep anyway**.
- **Chrome:** click **Keep** (or open the Downloads page and choose **Download suspicious file**).

## 2. Run the installer

Open **Vyzcue-Setup.exe**. Vyzcue is free and its installer isn't code-signed yet, so Windows asks you to confirm once:

1. Windows shows a blue box: *"Windows protected your PC"*. Click **More info**.
2. Check the app name says **Vyzcue-Setup.exe**, then click **Run anyway**.
3. If Windows asks *"Do you want to allow this app to make changes?"*, click **Yes**.

Then follow the installer:

- Choose **Only for me** (no admin password needed) or **Anyone who uses this computer**.
- Keep the suggested folder, or pick another, and click **Install**.
- Leave **Run Vyzcue** ticked and click **Finish**.

Vyzcue is now in the Start menu and on your desktop.

## 3. Allow the microphone

Vyzcue needs your microphone to hear you. It hears the other people on the call through your computer's sound, so there's nothing else to allow.

If your own voice isn't picked up: **Settings → Privacy & security → Microphone**, turn on **Microphone access** and **Let desktop apps access your microphone**, then quit and reopen Vyzcue.

## 4. Add your two keys

The setup screen walks you through it, with a Test button for each:

- **Deepgram** (speech to text). New accounts get free starting credit.
- **Claude** (Anthropic) for notes and coaching. Needs a few dollars of prepaid credit.

Keys stay on your computer, locked with your Windows login. You pay the providers directly, usually a few cents a meeting.

## Updating

Nothing to do. Vyzcue checks for updates by itself, downloads them in the background and installs them when you quit the app. To check now: Settings → About & updates → **Check for updates**.

## Already had Meeting Noter?

Same app, new name: install Vyzcue and your meetings and keys carry over. If the old Meeting Noter is still in your apps list, uninstall it after Vyzcue opens.

## Still stuck?

- **No "Run anyway" button:** you clicked the box instead of **More info**. Open the file again and click **More info** first.
- **Window doesn't fit the screen** (small or 1366×768 screens): press **Windows key + ↑** to maximise it.
- **Your organisation blocks unsigned apps** (work laptops): you'll need your IT team to allow it, or use a personal computer.
- **Remove it:** Settings → Apps → Installed apps → **Vyzcue** → Uninstall. Your meetings stay in `%APPDATA%\meeting-noter` until you delete that folder.

Questions: teamvyzma@vyzma.ai
