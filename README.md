# clean-this-mac

AI tools leave gigabytes on your Mac. This small terminal tool shows what they left, then cleans it after one question. It clears the usual system and dev caches too.

One Bash file. No install step, no account, no tracking. It runs on the Bash that ships with macOS.

```text
   .-------------.
   | .---------. |    Hello, I had a look around.
   | |  o   o  | |
   | |  \___/  | |    disk  [##############..........]
   | '---------' |    free  210.4 GB of 494.4 GB (42%, plenty of room)
   |        ===  |    junk  6.1 GB safe to clean
   '-------------'
     /_________\

  y  clean everything above
  s  AI + system caches only
  n  nothing

  ? clean [y/s/N]
```

## Install

```bash
mkdir -p ~/.local/bin && curl -fsSL https://raw.githubusercontent.com/irshaid/clean-this-mac/main/clean-this-mac -o ~/.local/bin/clean-this-mac && chmod +x ~/.local/bin/clean-this-mac
```

It is one readable Bash script, so you can [read it first](clean-this-mac).

If your terminal cannot find the command, add this line to `~/.zshrc` and open a new window:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Use

| Command | What it does |
|---|---|
| `clean-this-mac` | Shows everything, then asks once |
| `clean-this-mac -n` | Shows sizes only, deletes nothing |
| `clean-this-mac -y` | Cleans the safe group without asking |

Start with `-n` the first time.

## What it cleans

**AI tools.** These rebuild on their own:

- App caches of Claude, ChatGPT + Codex, Cursor, Windsurf, Antigravity and VS Code
- Old Claude Code versions (the current one and any open one are kept)
- Codex runtimes
- HuggingFace download cache

An app that is open is skipped, and the tool tells you how much you would gain by quitting it. Sign-ins, settings and extensions stay.

**System and dev caches.** uv, pip, npm, pnpm, Homebrew, app caches and logs, Xcode build data.

**Ask first.** Cleaned only if you answer `y`:

- Local AI models: Whisper, HuggingFace, FastEmbed, Ollama, LM Studio
- Claude Code and Codex chats older than 90 days
- Docker build cache and unused images (OrbStack only)
- Trash

**Shown, never deleted.** Claude's virtual machine, your biggest folders, how much they changed since the last scan, files over 1 GB, and old downloads.

## Before you answer `y`

Deleted files do not go to the Trash. These cannot be brought back:

- anything already in the Trash
- old AI chats
- Docker images you built only on this Mac

Docker containers and volumes are not touched.

## Permissions

macOS may hide the Trash and some folders from your terminal. To include them, turn on Full Disk Access for your terminal app in System Settings > Privacy & Security. This lets the terminal read all your files, so it is optional.

## Privacy

The tool sends nothing about you or your files. It saves one list of folder sizes in `~/.local/state/clean-this-mac`, to show what grew.

## Not affiliated

This is an independent project. It is not connected to MacPaw or CleanMyMac.

## License

MIT
