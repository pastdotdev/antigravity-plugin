# past.dev

One memory for every teammate and every agent on the project, with dated sources.

- **A brief at the start.** Each conversation opens with what past.dev knows about the project.
- **Recall before every prompt.** The model reads what past.dev recalls for your prompt before it
  answers, and calls `past_recall` for more.
- **Every conversation becomes memory.** Your prompts and the agent's prose, never tool output or
  files, are sent in sittings once a conversation goes quiet.

## Set up

1. Create a project API key in the [past.dev console](https://app.past.dev), under **Build › API
   keys**.
2. In a new conversation, run `/past-connect <project-api-key> <identity>` and let the command run
   outside the sandbox.
3. Run `/past-status` to check the connection.

Needs Node 16 or later. What leaves your machine, and how to turn each part off:
[github.com/pastdotdev/antigravity-plugin](https://github.com/pastdotdev/antigravity-plugin).
