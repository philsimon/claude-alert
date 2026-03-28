# claude-alert

A simple Claude Code hook that plays a sound when it finishes a response or needs your input (Mac only). For a much more sophisticated version that works across a number of AI tools, click [here](https://github.com/PeonPing/peon-ping).

## What It Does

- Plays a short Ping sound when Claude finishes a task (`Stop` event)
- Plays the same sound when Claude sends a notification asking for your attention (`Notification` event)

Useful when you step away while Claude works — the sound tells you when it's done or waiting on you.

## Requirements

- macOS (uses `afplay`, built into macOS)
- [Claude Code](https://claude.ai/code)

## Install

Open `~/.claude/settings.json` and add the `hooks` block. If you already have a `hooks` section, merge it in.

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Ping.aiff -v 0.7 2>/dev/null || true",
            "async": true
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Ping.aiff -v 0.7 2>/dev/null || true",
            "async": true
          }
        ]
      }
    ]
  }
}
```

Save the file. The hook takes effect immediately — no restart needed.

## Customization

**Change the sound** — replace `Ping.aiff` with any file in `/System/Library/Sounds/`:

```
Basso.aiff   Blow.aiff    Bottle.aiff  Frog.aiff
Funk.aiff    Glass.aiff   Hero.aiff    Morse.aiff
Ping.aiff    Pop.aiff     Purr.aiff    Sosumi.aiff
Submarine.aiff  Tink.aiff
```

**Change the volume** — adjust the `-v` value (range: `0.0` to `1.0`):

```bash
afplay /System/Library/Sounds/Ping.aiff -v 0.5   # quieter
afplay /System/Library/Sounds/Ping.aiff -v 1.0   # full volume
```

**Use a custom sound file** — point `afplay` at any `.aiff`, `.mp3`, or `.wav` file:

```bash
afplay /path/to/your/sound.mp3 -v 0.7 2>/dev/null || true
```

## How It Works

Claude Code supports [hooks](https://docs.anthropic.com/en/docs/claude-code/hooks) — shell commands that run automatically on lifecycle events. This uses two:

- **`Stop`** — fires when Claude finishes a response
- **`Notification`** — fires when Claude Code sends a notification (e.g., waiting for input)

Both hooks use `async: true` so the sound plays without blocking Claude's next response. The `2>/dev/null || true` suppresses errors silently if `afplay` isn't available.

## License

MIT — copyright Phil Simon 2026
