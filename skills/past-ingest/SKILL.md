---
name: past-ingest
description: Send one Antigravity conversation to past.dev now, without waiting for it to go quiet. Run it only when the person asks for it.
disable-model-invocation: true
---

# Send a conversation to past.dev now

Run this command outside the sandbox from the first try (`BypassSandbox: true`): it sends to past.dev over the network. Give the conversation's id, or its first characters, when the person named one. Without an id it sends the conversation most recently active in this folder. Show what it prints, word for word.

```bash
sh "$HOME/.past/antigravity/past" ingest [conversation]
```
