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

## Update Utter

### One-time setup

If you installed by dragging the app in Finder, run the [Terminal installer](#install-in-terminal)
once to get the update command.

After installing, paste this block into Terminal. It lets you type
`utter-update` in this window and future windows using the default macOS
shell (zsh). Skip it if `utter-update` already works.

```zsh
if ! command -v utter-update >/dev/null; then
  printf '\n%s\n' 'export PATH="$PATH:$HOME/.local/bin"' >> ~/.zshrc
  export PATH="$PATH:$HOME/.local/bin"
fi
```

### Every time you want to update

1. Click the waveform in the menu bar and choose **Quit**.
2. Open Terminal, type the command below and press Return.

```zsh
utter-update
```

Utter opens automatically after installing a new version. If Terminal says
you're already up to date, reopen Utter from your Applications folder.

**Seeing “command not found”?** Run `~/.local/bin/utter-update` instead.
This also works if you prefer to skip the one-time setup. If the file is
missing, run the [Terminal installer](#install-in-terminal) again.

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
