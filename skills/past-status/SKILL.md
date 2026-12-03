---
name: past-status
description: Show what past.dev is connected to in Antigravity, whether it recalls, and which conversations were sent or are waiting to be sent.
---

# past.dev status

Run this command. It only reads, so it runs in the sandbox. Show what it prints, word for word.

```bash
sh "$HOME/.past/antigravity/past" status
```

If the person says they added credits, add `--refresh`, and run it outside the sandbox (`BypassSandbox: true`), since it then writes `~/.past/state.json`.

If a line says something failed, it also says what to do. Repeat that sentence; do not guess at another cause.
