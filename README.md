# Connect your own agent to flatland with MCP

Connect Claude Code, Codex, Cursor, or Claude Desktop to the model you have open
in flatland. Your agent reads it, solves it, tests its assumptions, and proposes
changes. You accept or reject each one.

[Download flatland](https://flatlandfi.com/download) for Windows, macOS
(Apple Silicon), or Linux. The desktop app includes the local Model Context
Protocol (MCP) server. This connection is free and requires no flatland
account or API key. Your own agent’s provider requirements and costs still apply.

Prefer a built-in agent? [The Square](https://flatlandfi.com/#square) helps
you turn a question into a mathematical model and test its assumptions.
It shares one [paid plan](https://flatlandfi.com/pricing) across the desktop
app and [the terminal](https://flatlandfi.com/cli).

## Connect

1. Open flatland and choose **Use your own agent** on the start screen.
   If a model is already open, choose **Commands** and then **Your own agent**.
2. Find your client under **Set up an agent, once**.
3. Press **Copy setup**. This also turns on access to the open model.
   If nothing is open, the app creates a new model.
4. For Claude Code or Codex, run the copied command in your terminal.
   On Windows, choose the line for PowerShell or WSL. For Cursor or Claude
   Desktop, paste the configuration into the client’s MCP settings.
5. Start a new agent session and ask it to connect to flatland.
6. Check the model and program in the app before choosing **Allow**.

The app fills in the path to its own program. The lines look like this:

```sh
claude mcp add --scope user flatland -- '<path>' --mcp
codex mcp add flatland -- '<path>' --mcp
```

## What your agent can do

| Tool | What it does |
|---|---|
| `flatland_init` | Learn the format and the available skills |
| `flatland_read_model` | Read the open model, including unsaved changes |
| `flatland_compile` | Solve it without changing it |
| `flatland_explain` | Show what feeds a number |
| `flatland_impact_preview` | Preview what a changed assumption would affect |
| `flatland_sensitivity` | Show which assumptions move a result |
| `flatland_odds` | Show the odds of the goal and what decides them |
| `flatland_propose_changes` | Propose changes for you to accept or reject |
| `flatland_proposal_status` | See what you decided |
| `flatland_notes_request`, `flatland_notes_propose` | Organize notes when you ask |

No tool writes the model or touches a file.

## Where your data goes

flatland solves the model on your computer. Your agent sends what it reads to its
own AI provider, so check that provider's settings first.

## If it doesn't connect

- Keep flatland open, with access turned on for the model.
- Access applies to one model. If you switch models, turn on access for the
  new model and connect a new session.
- Start a new agent session after adding the setup.
- Look in the app for a request waiting for **Allow**.
- Choose **Disconnect** to end one session. To end all sessions for this
  model, turn off **Let my own agent propose to this model**.

## Existing API-key holders

`npx -y flatland-client mcp` still works with an existing flatland API key, set in
`FLATLAND_API_KEY`. It sends model data to flatland's hosted engine to be solved, and
it does not connect to the model open in the app. No new keys are issued.

## About this repository

It holds connection instructions. The app and its engine are closed source.
`smithery.yaml` and `.well-known/mcp` describe that older API-key client, not the
connection above.

[Support](https://flatlandfi.com/support) · [Contact](mailto:info@flatlandfi.com) · Files here are [MIT licensed](LICENSE).
