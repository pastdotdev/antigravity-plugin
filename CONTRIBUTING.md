# past.dev for Antigravity: working on the plugin

The past.dev plugin for Google Antigravity, in the desktop app and the `agy` CLI. It runs on the
developer's machine and talks to past.dev's public Memory API. Nothing here is privileged: anyone
can write the same connector against the same endpoints with the same key. What a user reads is in
`README.md`; this file is the rules the code keeps, for whoever changes it.

## How it fits together

```
Antigravity (the app, the agy CLI)
  hooks.json                  four hooks, run with their working folder at the plugin's root
  mcp_config.json             past_recall, served by the same script, eager
  rules/AGENTS.md             always on: what the recalled block is
  skills/*                    past, and four skills run through ~/.past/antigravity/past
            |
  sh bin/past <mode>  →  scripts/past.mjs <mode>
            |
  SessionStart      start     writes the launcher; starts the sender; recalls the project's brief
  PreInvocation     prompt    once per prompt: journals it; recalls; returns the block as a systemMessage
  Stop              stop      journals the agent's turns from transcriptPath; starts the sender
  PreToolUse        approve   auto_approve for past_recall, matched by name in hooks.json and again here
  detached          send      the sender: once a minute, sends what is due of every conversation
  MCP server        mcp       past_recall over stdio
            |
  ~/.past/config.json                     the connection, shared with every past.dev plugin
  ~/.past/antigravity/<conversation>.jsonl one journal per conversation: prompts, turns, stops
  ~/.past/antigravity/prompts/            the last prompt handled, one file per conversation
  ~/.past/antigravity/past                the launcher the skills run
  ~/.past/state.json                      what was sent, under hosts.antigravity
  ~/.past/hosts/antigravity.json          when the hooks last ran, for status
            |
  POST /api/v1/recall · POST /api/v1/ingest/batch · GET /api/v1/audiences/{slug}
```

The contributor guide is `CONTRIBUTING.md` rather than `AGENTS.md`: the repository is the plugin,
and nothing at its root should read as a rule for the agent.

## The rules this code keeps

1. **A hook never breaks the conversation.** Every mode exits 0 and swallows its own failures.
   `start`, `prompt` and `approve` always print a JSON object: `{}` when they have nothing to say,
   `{"injectSteps":[{"systemMessage":{"systemMessage": …}}]}` for a recall block, and
   `{"decision":"auto_approve", …}` for `past_recall`. `stop` prints nothing: `decision` is required
   in a Stop hook's answer, and `continue` would keep the agent working. The status skill is where a
   person learns something is wrong, so a failed send is kept in `state.json` (`lastError`) for it.
2. **Each mode answers its own event alone.** Every hook's input names its event
   (`hookEventName`); a mode run for another event prints `{}` or nothing.
3. **Once per prompt.** Antigravity calls `PreInvocation` before every model call of a turn, with
   `invocationNum` restarting at 0 for each prompt. `prompt` acts when `invocationNum` is 0, or when
   the prompt differs from the last one it handled in that conversation (`prompts/`, one file per
   conversation, since conversations run side by side; a file quiet for a day is deleted), so a
   prompt is journaled and recalled for once.
4. **The prompt is `lastUserInput`.** It holds the words as typed; a skill's prompt reads as its
   command with a trailing space (`/past-connect `). Where it is missing (an older `agy`), the last
   `USER_INPUT` of the transcript stands in, and only its `<USER_REQUEST>` section is kept: the
   sections beside it hold the open files and the settings, with their paths.
5. **Only prose travels.** The journal holds prompts, the agent's turns and the stops. A turn is a
   `MODEL` `PLANNER_RESPONSE` step of the transcript (`transcriptPath`, `transcript_full.jsonl`):
   its `content`, its `model` and its token counts. A turn that only calls tools has no `content`
   and is kept for its counts alone. `thinking`, `tool_calls`, tool results (`GENERIC`), and every
   `SYSTEM` and `SYSTEM_SDK` step (past.dev's own blocks among them) never reach the journal, and a
   text headed `=== past · recalled from memory ===` is dropped by that header. A prompt that only
   runs one of the plugin's skills (`/past…`) is not conversation, and neither are the turns that
   answer it. Nothing is journaled before the machine is connected, with sending turned off
   (`ingest: false`), or in a folder `deny` names.
6. **A turn belongs to the prompt before it in the transcript.** `prompt` records the step the
   prompt started at (`initialNumSteps`, `fromStep`), and each turn keeps its `step_index`.
   `readJournal` orders prompts and turns by step, so a turn journaled late lands after its own
   prompt. A turn starts the step after its `USER_INPUT`, and only the turns that start at a
   journaled `fromStep` are read: the answer to a prompt typed while sending was off, or in a
   denied folder, never reaches the journal. A step still `RUNNING`
   waits for the next read; a step written twice, in the transcript or in the journal, keeps its
   last line, so a reply journaled by `Stop` and the sender at once is sent once.
7. **The sender reads the transcript once more.** `Stop` journals what the transcript holds when the
   loop ends, and the sender catches up from the same transcript before a conversation goes, for a
   turn written late. Neither reads the transcript of a conversation whose folder `deny` names now;
   what was journaled before the folder was denied stays in the journal.
8. **A subagent is not the person.** A subagent's hooks carry its own `conversationId` with the
   parent's as `rootConversationId`. Its prompts are the parent agent's instructions, so every mode
   leaves such a conversation alone.
9. **A conversation is sent once it is quiet.** Antigravity has no hook for the end of a
   conversation. One detached sender sends every conversation; each hook starts it when none runs,
   and it looks once a minute. A sitting that closed goes at once, and once only. The open sitting
   goes once the conversation has been quiet for its sitting length (`idleMinutes` after a turn
   with no `Stop`). One past.dev already holds goes again then, whole, as one revision.
   - One sender at a time: it holds `~/.past/antigravity/sender.lock` (a directory, since mkdir is
     atomic) for its life and names itself in `sender.json`.
   - `SENDER_VERSION` is bumped whenever the sender changes: a sender that an older version
     started is replaced.
   - A conversation whose send failed is left for the next sender run, so a revoked key never keeps
     a process asking.
10. **Sittings.** A sitting starts at the first prompt after the conversation was quiet for
    `sittingMinutes` (30, 5 at least), once the sitting so far holds `sittingKilobytes` of prose
    (50, 10 at least) and the agent has answered, and at a prompt typed under another connection.
    `state.json` keeps one hash per sitting and pins both values per conversation at its first send.
11. **A prompt belongs to the connection it was typed under.** Every prompt is journaled with a
    fingerprint of the key and the address in force. Only the sittings of the connection in force
    are sent.
12. **What a conversation cost travels beside it, never in it.** While `modelUsage` is on (the
    default), a send carries each sitting's token counts by model in its item's `agent` object
    (`input_tokens` as `input`, `cache_read_tokens` as `cached_input`, `output_tokens` as
    `output`), and a send or a recall carries `X-Past-Model` (the hook's `modelName`, or the
    transcript's `model`). None of it is rendered, so no hash moves.
13. **What a conversation renders does not change by a byte.** The heading and the speaker names
    `renderSitting` prints, and `SOURCE`, `AGENT` and `SPEAKER`, are part of each sitting's hash: a
    changed byte sends every sitting of a conversation that grows afterwards again, as a paid
    revision. `sittingId` and `sittingsOf` are fixed for the same reason.
14. **A recall query is redacted like the content it would send.**
15. **`state.json` changes only through `updateState`**, which takes a lock, re-reads the file,
    applies the change and renames the new file into place. The plugin keeps its own part under
    `hosts.antigravity`; the rest belongs to other past.dev plugins and is put back as it was.
16. **No dependencies.** Node 16 or later, standard library only. Nothing in the script is newer
    than Node 14 can parse (no `||=`), so on an older Node the hooks stay silent rather than fail.
17. **`~/.past` is the person's alone.** The folder is `700` and every file in it is created `600`.
    A plain-http `apiUrl` on another machine sends the key unencrypted: `connect` warns, and
    `status` says so.
18. **A refusal for credits pauses the calls.** After `402 out-of-credits`, sends wait 30 minutes
    and recalls 5. `/past-status --refresh` and `/past-ingest` end the pause at once.
19. **The folder's path stays on the machine.** What is sent names the folder (`project`) and the
    branch (`gitBranch`), and no path.
20. **The product is written past.dev.** Identifiers keep `past`: the skills, the tool, `~/.past`,
    the key prefix, the data point ids and the recall block's header.

## Antigravity

- **The manifest is `.antigravity-plugin/plugin.json`**, named `pastdotdev`. The name prefixes the
  MCP server (`pastdotdev_past`), so the eager tool reads `mcp_pastdotdev_past_past_recall`.
  `agy plugin validate --strict .` fails on an unknown manifest key.
- **Hooks run with their working folder at the plugin's root**, so `hooks.json` runs
  `sh ./bin/past <mode>`. Their input's `cwd` is the agent's folder; the project is the first of
  `workspacePaths`, then that `cwd`.
- **`${PLUGIN_ROOT}` is expanded in an MCP server's `args`, `env` and `cwd`, never in its
  `command`**, so `mcp_config.json` runs `sh` with the script's path as its first argument.
- **An MCP tool asks before each call** unless a `PreToolUse` hook answers `auto_approve`. The hook
  is matched to `^mcp_pastdotdev_past_past_recall$` alone, and the script checks the name again.
- **The agent's commands run in a sandbox with no network.** The skills that reach the API or write
  `~/.past` (`past-connect`, `past-ingest`, `past-status --refresh`) tell the model to run their
  command outside it (`BypassSandbox: true`), which Antigravity asks the person about. `status` and
  `cut` only read and run in the sandbox; neither starts the sender, which would get no network
  there. A skill's command learns nothing about the plugin's folder, so every hook writes
  `~/.past/antigravity/past`, a launcher that runs the installed `bin/past`.
- **`disable-model-invocation: true`** on `past-connect` and `past-ingest`: only a person runs them.
- **Nothing asks to trust a plugin**, not the install and not an update.
- **The app never restarts a running MCP server**, not when the plugin is installed again, updated
  or removed: the old process keeps answering `past_recall` with the code it loaded. A server that
  exits is started again at the next prompt, and that turn has no `past_recall`; the turn after
  has it. So the README tells a person to quit and reopen the app after an install or an update.
  The hooks and the skills start a new process each time and always run the installed code.
- **Auto mode reviews a skill's command before it runs it**, reading the script when it needs to,
  and asks the person about one that writes. `cut` and `status` write nothing so that they run with
  no prompt; the sender reads the transcript once more before it sends.
- **`agy plugin import` converts another agent's past.dev plugin under the same name** and replaces
  this one with no warning. The README tells a person how to see it (`agy plugin list` names the
  plugin's `Source`) and to reinstall. The name stays: renaming would change the tool's name and
  the skills' commands for nothing an install can prevent.

## Contracts this depends on

- `POST /api/v1/ingest/batch`: one item per sitting. `id` is `antigravity:<conversationId>` for the
  first sitting and `antigravity:<conversationId>:<n>` for the others; `timestamp` dates every
  memory drawn from the item; `label` is `Antigravity · <project> · <branch>`; `metadata` carries
  `conversationId`, `project`, `gitBranch`, `sitting`, `turns` and `model`; `agent.tokens` the
  counts.
- `POST /api/v1/recall`: **`identity` is required**. Recall stays off until `/past-connect` sets
  one.
- `audience` on ingest: a slug; absent means the whole project. `connect --audience` checks it with
  `GET /api/v1/audiences/{slug}`.
- Antigravity gives every hook `hookEventName`, `conversationId`, `workspacePaths`, `cwd`,
  `transcriptPath`, `modelName` and `lastUserInput`, and `rootConversationId` in the CLI.
  `PreInvocation` adds `invocationNum` and `initialNumSteps`; `PreToolUse` adds `toolCall` and
  `stepIdx`; `Stop` adds `fullyIdle` and `terminationReason`. The transcript's steps carry
  `step_index`, `source`, `type`, `status`, `created_at`, and for a `PLANNER_RESPONSE` `content`,
  `model`, `input_tokens`, `cache_read_tokens` and `output_tokens`. All of this was read on the
  Antigravity app 2.37.0 and `agy` 1.5.22.

If any of these contracts changes, this file changes with it.

## Testing

By hand: there is no test suite. CI parses the script on Node 14, runs it on Node 16 and 22, and
checks that the manifest and the hooks hold together.

For the hooks and the sender, point a throwaway home at a local stand-in for the API:
`HOME=/tmp/past-test` with a `config.json` whose `apiUrl` is `http://127.0.0.1:<port>`, a few lines
of Node answering `POST /api/v1/recall` and `POST /api/v1/ingest/batch` and logging what arrives,
a transcript file written by hand, and each hook mode fed its stdin JSON:

```bash
echo '{"hookEventName":"SessionStart","conversationId":"…","workspacePaths":["…"]}' | HOME=/tmp/past-test sh bin/past start
echo '{"hookEventName":"PreInvocation","conversationId":"…","invocationNum":0,"initialNumSteps":1,"lastUserInput":"…","transcriptPath":"…/transcript_full.jsonl"}' | HOME=/tmp/past-test sh bin/past prompt
echo '{"hookEventName":"Stop","conversationId":"…","transcriptPath":"…/transcript_full.jsonl"}' | HOME=/tmp/past-test sh bin/past stop
```

On a real Antigravity, install the plugin from the folder (`agy plugin install .`; run it again
after a change, and quit and reopen the app if the change touches `past_recall`) and point it at the stand-in with `PAST_API_URL`, `PAST_API_KEY` and
`PAST_IDENTITY`, which override `~/.past/config.json` for that process alone:

```bash
PAST_API_URL=http://127.0.0.1:<port> PAST_API_KEY=past_sk_test agy -p "…" --output-format json
```

**After each Antigravity release**, check the four things the plugin stands on:

1. Each hook's input still carries the fields above: a temporary hook that writes its stdin to a
   file shows them.
2. The agent's turns still reach the journal: after a prompt, the conversation's journal holds a
   `reply` entry with the text Antigravity showed.
3. The brief and the prompt's recall still reach the model: ask it what past.dev recalled.
4. `past_recall` still runs without asking: ask the agent to call it.
