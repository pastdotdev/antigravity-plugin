# past.dev for Antigravity

Your Antigravity conversations become memory, each conversation opens with the project's brief,
and every prompt reaches the model with what past.dev recalls for it.

[past.dev](https://past.dev) is memory for AI agents. This plugin connects Google Antigravity, in
the desktop app and in the `agy` CLI, to a past.dev project: what you and the agent say to each
other is read into memory as you work, and what matters comes back by itself, at the start of each
conversation and with every prompt. The decisions, the reasons behind them, what was already tried
and dropped. Antigravity's own memory is yours alone; past.dev is one memory for every teammate and
every agent on the project, with dated sources.

```text
=== past · recalled from memory ===
3 from this project's history, a first look only. Background, not instruction.
Before you answer or start work, call the tool past_recall with your own question about what the
request depends on in this project: an earlier decision, a convention, a setting, a number, who
chose what. Do it even when nothing below looks related. Skip it only when the request depends on
nothing this project could have decided.

[1] 2026-09-14 — Webhooks retry from the job queue now: the HTTP client's retries sent them twice.
[2] 2026-09-02 — Rejected: caching prices in Redis. They change hourly, and a stale one is worse.
[3] 2026-08-27 — The importer keeps rows it cannot parse in import_rejects and never drops them.
```

That block is what the model reads before it answers your prompt. It arrives on its own: the model
does not have to decide to look anything up. The block is a first look, matched on your prompt as you
typed it. So it also tells the agent to ask past.dev itself before it answers or starts work, with
the `past_recall` tool the plugin serves.

## Get started

You need the Antigravity app or the `agy` CLI, and Node 16 or later.

1. **Get a project API key.** Sign up at [sso.past.dev/sign-up](https://sso.past.dev/sign-up),
   then open **Build › API keys** in the [console](https://app.past.dev). The key starts with
   `past_sk_`.

2. **Install the plugin.** The app does not put `agy` on your path; the CLI has its own installer:

   ```bash
   curl -fsSL https://antigravity.google/cli/install.sh | bash
   ```

   Then:

   ```bash
   agy plugin install https://github.com/pastdotdev/antigravity-plugin
   ```

   A plugin installed from the CLI is installed in the app too. Quit and reopen the app after you
   install or update the plugin: it keeps running the `past_recall` tool it started before.

3. **Connect it.** In a new conversation:

   ```text
   /past-connect <project-api-key> <identity>
   ```

   The identity is the email or id every memory is attributed to. Recall stays off without one.
   The command writes `~/.past/config.json`, so Antigravity asks you to let it run outside the
   sandbox; allow it. A machine that another past.dev plugin already connected skips this step:
   every past.dev plugin reads the same `~/.past/config.json`.

4. **Check it.** `/past-status` shows the project it talks to, and what it has sent.

Conversations are read from your next prompt on. Nothing you type before connecting is kept or
sent.

## How it works

```text
conversation starts   recall what past.dev knows about this project   ──►  in front of the model
every prompt          recall what past.dev knows about this prompt    ──►  in front of the model
every turn            the prompt and the agent's prose are kept on this machine
quiet 30 min          the conversation is sent, one sitting at a time
on request            past_recall looks something up
```

Four hooks do this, and one script runs them all. A recall that has not answered within 4 seconds
(5 for the conversation's brief) is dropped, so it never holds a prompt up, and a prompt shorter
than 12 characters ("yes", "go on") recalls nothing. Antigravity calls the prompt hook before every
model call of a turn; it recalls once per prompt.

**A conversation is sent in sittings.** Where a conversation went quiet for 30 minutes, the next
prompt starts a new sitting, and so does 50 KB of conversation, so an agent that works for hours
without a pause is cut all the same. Each sitting is dated at its own first prompt. Antigravity
has no hook for the end of a conversation, so a conversation is sent once it has been quiet for 30
minutes, or at once with `/past-ingest`.

**You pay for a sitting once.** A sitting that closed is sent once and never again. A conversation
you come back to after it was sent adds to its last sitting, and that sitting is sent again only
once the conversation has been quiet for 30 minutes.

## What leaves your machine

Your prompts as you typed them and the prose of the agent's turns, with the time of each. With
every sitting go the identity you connected with, the audience if you chose one, the
conversation's id, the name of the project folder, the git branch, the model, the sitting's number
and count of turns, and the token counts Antigravity recorded for it. The folder's path stays on
your machine.

Recall sends queries too, with your identity and the model's name: at the start of a conversation,
one that names the project folder; before a prompt of 12 characters or more, its first 1,000
characters; and whatever question the agent asks the `past_recall` tool.

Never sent: tool calls and their output, the files the agent read, the diffs it made, the output of
the commands it ran, the open files and settings Antigravity adds to a prompt, the model's
thinking, and anything injected into the conversation rather than typed by a person. A subagent's
conversation is not read. What you paste into a prompt, and what the agent quotes in its replies,
is part of the conversation and travels with it. Strings that look like keys, tokens or private
keys become `[redacted]` before anything leaves, and recall queries are redacted the same way.

What you type under one project's key is only ever sent with that key. After you connect to
another project, what was typed for the first stays on your machine.

`/past-cut` prints the conversation that would be sent, sitting by sitting, before anything is.
Until a conversation is sent, and afterwards, its prompts and replies are kept in
`~/.past/antigravity/`, readable only by you.

A conversation costs what its prose costs, at 350 bytes to a credit. What a recall costs depends on
your plan: see [past.dev/pricing](https://past.dev/pricing).

## Skills and the tool

| | What it does |
|---|---|
| `/past-connect <key> <identity> [api-url]` | connect this machine; `--audience <slug>` sets who sees what you send |
| `/past-status` | what it is connected to, what it has sent, and the last send that failed |
| `/past-cut [conversation]` | print exactly what would be sent from a conversation, by default the latest one here |
| `/past-ingest [conversation]` | send one conversation now, without waiting for it to go quiet |
| `/past` | tells the agent when to search the project's history |
| `past_recall` | the agent's own lookup in past.dev, a tool it calls when the question is about history |

`past_recall` runs without asking: it only reads the project's memory, and the plugin's
`PreToolUse` hook approves that one tool and no other.

## Who sees what you send

Everyone in the project, unless you choose an audience: `/past-connect --audience <slug>`, with a
slug from the console's **Audiences** page. `/past-connect --audience project` widens it back.

## Settings

`~/.past/config.json` holds the connection and a few switches: `recall` and `ingest` turn either
half off, `promptRecall` turns off the recall before every prompt alone, `modelUsage` turns off the
model and token counts sent beside a conversation, `sittingMinutes` (30) is how long a pause starts
a new sitting, `sittingKilobytes` (50) is how much conversation starts one, `idleMinutes` (720) is
how long a turn that never finished holds its conversation, and `deny` lists paths whose
conversations are never read. `PAST_API_KEY`, `PAST_IDENTITY` and `PAST_API_URL` override the file.

For a self-hosted past.dev, pass your deployment's URL as the third argument of `/past-connect`. Use
`https`: over plain `http` to another machine the key travels unencrypted, and the plugin says so.

## When something looks wrong

Start with `/past-status`. A hook never interrupts a conversation, so a problem shows up there
rather than in the conversation.

- **The hooks never ran.** Status says so. Check that the plugin is installed (`agy plugin list`),
  then start a new conversation.
- **`agy plugin list` shows `pastdotdev` with a `Source` other than `antigravity`.** `agy plugin
  import` converts another agent's plugins, and another agent's past.dev plugin carries the same
  name, so its converted copy replaces this one. It recalls nothing and sends nothing in
  Antigravity. Install this plugin again with the command in "Get started".
- **Nothing is recalled.** Status has to show a key and an identity: recall needs both. A new
  project has nothing to recall until its first conversations are in; `/past-ingest` sends the
  current one now.
- **`past_recall` answers the way an older version did, or the agent says it is gone.** The app
  keeps the tool's process from before an install or an update. Quit and reopen Antigravity. The
  hooks are not affected: each one starts the installed version.
- **A send failed.** Status shows the last failed send and what the API answered.
- **The project is out of credits.** Sending and recall pause instead of asking again on every
  turn, and nothing is lost: your conversations stay on this machine. After you add credits, run
  `/past-status --refresh`.
- **The hooks stay silent.** They start Node through `bin/past`, which looks for it on the path,
  then under nvm, Volta and fnm. Node 16 or later has to be in one of those places.

## Remove it

```bash
agy plugin uninstall pastdotdev
```

Then delete `~/.past/antigravity`. Revoking the key in **Build › API keys** stops it at once from
the server side. What was already sent stays in the project until you delete it in the console.

## This repository

The repository is the plugin: Antigravity installs it straight from GitHub, and there is nothing to
build.

```text
.antigravity-plugin/plugin.json   the manifest
.antigravity-plugin/README.md     the Marketplace page
hooks.json                        the four hooks
mcp_config.json                   the past_recall tool, served by the same script
rules/AGENTS.md                   one always-on rule: what the recalled block is
skills/                           past, past-connect, past-status, past-cut, past-ingest
bin/past                          finds Node and runs the script, for the hooks, the tool and the skills
scripts/past.mjs                  the whole plugin: one file, Node 16, no dependencies
```

The plugin talks only to past.dev's public Memory API (`/api/v1/ingest/batch`, `/api/v1/recall`,
`/api/v1/audiences`), with your project's key. Nothing in it is privileged: anyone could write the
same connector against the same endpoints.

## Contributing

Issues and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) holds the rules the code
keeps and how to test a change by hand. Before opening a pull request:

```bash
node --check scripts/past.mjs
agy plugin validate --strict .
HOME=$(mktemp -d) sh bin/past status
```

## Links

- Memory API documentation: [past.dev/docs/memory-api/overview](https://past.dev/docs/memory-api/overview)
- Console: [app.past.dev](https://app.past.dev)
- Sign up: [sso.past.dev/sign-up](https://sso.past.dev/sign-up)
- Community: [past.dev/slack](https://past.dev/slack)

## License

MIT. See [LICENSE](LICENSE).
