# Clipforge

**Drop in your raw footage, get a finished video.** Clipforge is a free desktop video editor that cuts silences, filler words and retakes, adds captions you can edit and style, adds music, titles and transitions, and exports ready-to-post videos for YouTube, TikTok, Instagram and Facebook.

It runs on your own computer, so your footage stays private.

## Download

Get the newest version from the **[latest release](../../releases/latest)**:

| Your computer | File to download |
| --- | --- |
| **Windows 10 or 11** (64-bit) | `Clipforge_X.Y.Z_x64-setup.exe` |
| **Mac with Apple Silicon** (M1 or later, macOS 13 or later) | `Clipforge_X.Y.Z_aarch64.dmg` (coming with the next version) |

Intel Macs aren't supported yet. Ignore the `.sig`, `.tar.gz` and `latest.json` files: the app uses them to update itself.

## Install on Windows

1. Run `Clipforge_X.Y.Z_x64-setup.exe`.
2. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. Clipforge isn't code-signed with a paid certificate yet, so Windows doesn't recognise it.
3. Follow the installer. Clipforge installs for your user only and doesn't need administrator rights.

## Install on a Mac

1. Open `Clipforge_X.Y.Z_aarch64.dmg` and drag **Clipforge** into **Applications**.
2. Open Clipforge from Applications. macOS blocks it the first time, because it isn't notarised by Apple yet:
   - **macOS 15 (Sequoia) or later:** click **Done**, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Clipforge, then confirm.
   - **macOS 13 or 14:** right-click (or Control-click) Clipforge in Applications, choose **Open**, then **Open** again.

   You only need to do this once.
3. When you record your screen or camera, macOS asks for permission. After an update it may ask again.

## AI features

Clipforge uses Claude for its AI editing. Some AI features need a Claude account, signed in through the Claude Code app. Cutting, captions and export work without one.

## Updates

Once installed, Clipforge checks this page once when it starts and tells you when a new version is out. **Update** downloads it, checks its signature, and restarts into the new version. Your projects and settings are kept. You can turn the check off in **Settings → Updates**.

Clipforge only installs updates signed with the key built into the app, so a changed or swapped file is never installed. The check sends nothing about you or your projects.

## Feedback and bugs

Found a bug or have an idea? **[Open an issue](../../issues/new/choose)** and pick *Bug report* or *Idea or request*. Include your Clipforge version (Settings → About), your Windows or macOS version, and a screenshot if you can.

Issues are public, so please leave out private details and videos you don't want others to see.

---

This repo holds releases only. There is no source code here.
