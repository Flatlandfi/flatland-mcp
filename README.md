# Connect your own agent to flatland

[flatland](https://flatlandfi.com) is a quantitative reasoning platform.
Use the Model Context Protocol (MCP) to let your agent inspect the model open
in the desktop app, run calculations, and propose changes. You decide what
to accept.

The desktop app includes the local MCP server. No flatland account, API key,
or subscription is required for this connection. Your agent’s own provider
requirements and costs still apply.

## Connect to the desktop app

1. [Download flatland](https://flatlandfi.com/download) and open the app.
   Choose **Use your own agent** on the start screen. With a model open,
   open **Commands** and choose **Your own agent**.
2. Under **Set up an agent, once**, choose **Copy setup** for your agent.
   This copies the configuration for your installation and turns on access
   for this model. Starting with nothing open creates a new model.
3. For Claude Code or Codex, run the copied command in your terminal.
   On Windows, choose the line for PowerShell or WSL as appropriate.
   For Cursor or Claude Desktop, paste the copied configuration into the
   client’s MCP settings.
4. Start a new agent session and ask it to connect to flatland. When the
   app prompts you, check the model and program before choosing **Allow**.
5. Ask your agent to explain what drives the result or preview a change.
   Review proposals in the app and save the model there.

For example, with a household energy model open, ask:

> If electricity gets more expensive next winter, how much would we have
> to cut usage to stay within budget? Show me which assumptions matter.

## Access and data

The agent can read the open model, including unsaved changes. It may send
model data to its AI provider. Check its data settings before allowing access.
The local MCP tools cannot save files or make a handoff.

The [Square](https://flatlandfi.com/#square) is flatland’s own quantitative
reasoning agent. It uses a [paid plan](https://flatlandfi.com/pricing) shared
between the desktop app and [the terminal](https://flatlandfi.com/cli).

## Troubleshooting

- **The agent cannot connect.** Keep the app open. Check **Let my own agent
  propose to this model** and make sure another window does not hold the
  connection. Use the setup copied from the current installation.
- **The tools do not appear.** Check the client’s MCP configuration and
  start a new session.
- **The agent is waiting.** Check the app for an access prompt or a proposal
  that needs your decision.
- **You changed models or used Save As.** Reconnect to the intended model
  and approve the new session.
- **You want to stop access.** Choose **Disconnect** for one session or
  turn off **Let my own agent propose to this model** for all sessions.
  Remove the MCP entry from your client if you no longer need it.

[Connection guide](https://flatlandfi.com/agents) ·
[Tools and model format](https://flatlandfi.com/format) ·
[Support](https://flatlandfi.com/support)

## Existing API-key holders

The legacy hosted connection uses a different client:

```sh
npx -y flatland-client mcp
```

This command is for existing flatland API-key holders. Supply the key through
the `FLATLAND_API_KEY` environment variable or the client's local
configuration. It keeps model files on your machine and sends model data to
the hosted engine for computation. It does not connect to the model open in
the desktop app.

For local modeling, use [your own agent in the desktop app](https://flatlandfi.com/agents).

## About this repository

This repository holds public connection guidance and legacy registry
manifests. The `smithery.yaml` and `.well-known/mcp` files describe the
API-key client, separately from the desktop connection. Editing them does not update an
existing third-party listing.

The modeling engine's source is not in this repository.

[Contact](mailto:info@flatlandfi.com).

## License

Files in this repository are MIT licensed — see [LICENSE](LICENSE).
