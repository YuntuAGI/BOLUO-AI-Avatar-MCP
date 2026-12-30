# BOLUO AI Avatar MCP

[中文指南](README.md) · [Setup wizard](https://boluoagi.com/agent/install?lang=en) · [MCP tutorial](https://boluoagi.com/en/avatar-mcp) · [Talking avatar videos](https://boluoagi.com/en/ai-avatar) · [Pricing](https://boluoagi.com/en/pricing#avatar-cost)

Create a talking avatar video from a script or your own voice recording in an AI assistant. Reuse an authorized presenter, review the credit quote and open the finished video in your BOLUO account. The clean video leaves captions, cutaways and music to your editor.

**Hosted endpoint** `https://boluoagi.com/mcp` · Streamable HTTP · OAuth 2.0 with PKCE

This repository contains the official client configurations and user guides. BOLUO hosts the generation service. Avatar generation requires a BOLUO account, an eligible paid plan and credits. The free trial covers images only.

## Connect one client

Use the [setup wizard](https://boluoagi.com/agent/install?lang=en) or choose the appropriate configuration below. Merge only the `boluo` entry if you already use other servers. Verify the domain, account and requested permissions before approving the browser prompt.

| Client | Setup |
| --- | --- |
| WorkBuddy | Open the project package from the wizard and enable boluo under Plugins → MCP Servers. [Configuration](examples/workbuddy.json) |
| Doubao | Use the personal plugin option if available. Download the package from the wizard. [Configuration](examples/doubao.json) |
| Cursor | Merge the [Cursor example](examples/cursor.json) into `.cursor/mcp.json`. |
| VS Code | Merge the [VS Code example](examples/vscode.json) into `.vscode/mcp.json` and start boluo. |

### Codex CLI

```sh
codex mcp add boluo --url https://boluoagi.com/mcp
```

If authorization did not start automatically, run `codex mcp login boluo`.

### Claude Code

```sh
claude mcp add --transport http --callback-port 8787 boluo https://boluoagi.com/mcp
```

Open `/mcp` in Claude Code and authenticate boluo. Other clients need a supported OAuth callback.

## Check the connection before spending credits

> List the available BOLUO tool names and descriptions only. Do not call tools, upload files or create a video.

| Tool | Purpose |
| --- | --- |
| `boluo_talk_upload` | Get a personal upload page for a video or audio clip and check upload status. |
| `boluo_talk_create` | Request a video from a script or uploaded audio. Follow the setup and approval steps. |
| `boluo_talk_status` | Check the original request and get a link to the finished work. |

## Make a first video

Choose a default presenter and voice in BOLUO. Only use media and voices you have permission to use. The following prompts can start a billable workflow. Disable any one-time spending approval first if you want to review the quote manually.

> Use my default BOLUO presenter and voice to say “For a more natural camera angle, raise your phone to eye level.” Submit once, keep the request ID and let me review the quote myself.

> Give me a BOLUO audio upload page. After I upload my recording, use that audio with my existing presenter. Keep my original voice and send me the approval page.

Using your own audio avoids text-to-speech fees. Video generation still costs credits. Review the quote in BOLUO before confirming. An optional spending cap covers one request for ten minutes. Use the [calculator](https://boluoagi.com/en/pricing#avatar-cost) to estimate a batch at the same quoted price, excluding membership fees.

## Troubleshooting

- A direct visit to the endpoint may return HTTP 401. Start OAuth through the client. If the callback fails, try the configuration for a supported client.
- The remote service cannot read a local path. Request a personal upload page, then sign in and upload the file yourself.
- Lost connection? Check the original `requestKey` before retrying. See [request and recovery examples](examples/requests.md).
- Revoke the connection under your account’s MCP settings. Keep tokens, approval URLs, private work links and media out of public issues.

The hosted backend, models and deployment are private. This repository provides client integration examples only.
