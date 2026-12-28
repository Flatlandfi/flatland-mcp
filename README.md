# flatland mcp

Connect Claude Code, Codex, Cursor, or Claude Desktop to the model you have open
in flatland. Your agent reads it, solves it, tests its assumptions, and proposes
changes. You accept or reject each one.

Free. No flatland account or API key. [Download flatland](https://flatlandfi.com/download)
for Windows, macOS (Apple Silicon), or Linux.

## Connect

1. Open a model in flatland.
2. Open **Commands** and choose **Your own agent**.
3. Press **Copy setup** for your agent. This also turns on access to the open model.
4. Run the copied line in your terminal, or paste it into your agent's MCP settings.
5. Start a new agent session and ask it to connect to flatland.
6. Choose **Allow** in the app.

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
- Start a new agent session after adding the setup.
- Look in the app for a request waiting for **Allow**.
- To stop access, turn off **Let my own agent propose to this model**.

## Existing API-key holders

`npx -y flatland-client mcp` still works with an existing flatland API key, set in
`FLATLAND_API_KEY`. It sends model data to flatland's hosted engine to be solved, and
it does not connect to the model open in the app. No new keys are issued.

## About this repository

It holds connection instructions. The app and its engine are closed source.
`smithery.yaml` and `.well-known/mcp` describe that older API-key client, not the
connection above.

[Support](https://flatlandfi.com/support) · [Contact](mailto:info@flatlandfi.com) · Files here are [MIT licensed](LICENSE).
