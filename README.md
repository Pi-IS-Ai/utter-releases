# Utter

On-device dictation for **Apple Silicon Macs running macOS 26 or later**.
Hold **right Option**, speak, then release to insert text in the focused app.
Press Escape to cancel.

[Download Utter.zip](https://github.com/Pi-IS-Ai/utter-releases/releases/latest/download/Utter.zip) · [All releases](https://github.com/Pi-IS-Ai/utter-releases/releases)

## Install in Terminal

Quit Utter first if it's already running. Paste this into Terminal. It uses
the tools included with macOS and needs no GitHub account or administrator access.

```bash
installer=$(mktemp) &&
curl -q -fsSL --proto '=https' --proto-redir '=https' https://github.com/Pi-IS-Ai/utter-releases/releases/latest/download/install-utter.sh -o "$installer" &&
/bin/bash "$installer"
```

The installer checks the download's SHA-256 checksum, app signature, bundle
identifier and version. It installs `~/Applications/Utter.app` and links
`~/.local/bin/utter-update` to the updater inside the app.

## Update

Quit Utter from the menu bar, then run this in Terminal.

```bash
~/.local/bin/utter-update
```

If `~/.local/bin` is already on your PATH, just type `utter-update`.
The command checks GitHub when you run it and skips the download if you're
current. Utter does not check for updates in the background.

## Install in Finder

Download **Utter.zip** from the latest release, expand it and move **Utter.app**
into the Applications folder in your home directory. Create the folder if
needed. Quit Utter before replacing an older copy. Repeat these steps to
update, or use the Terminal installer above to enable the update command.

## First use

These builds are ad hoc signed and have no Apple notarization. Only install
releases you trust. If macOS cannot verify the developer, see
[Apple's guide to opening apps safely](https://support.apple.com/en-us/102445).

1. Open Utter and click the waveform in the menu bar.
2. Allow Microphone, Accessibility and Input Monitoring. Reopen Utter if
   prompted. macOS may ask again after an update.
3. Follow the setup prompts to avoid keyboard conflicts and prepare Apple
   Speech. macOS may download a missing language model.
4. Click the test field, hold right Option, speak and release. Click **Finish setup**.

Your speech is transcribed on your Mac. The release files here contain the
compiled app, its checksum and the installer. GitHub's source archives only
include the contents of this distribution repository.
