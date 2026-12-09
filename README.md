# PiAPI plugins

Public plugin configurations and skills for AI assistants, maintained by PiAPI. The initial package supports Claude; other platform packages can be added separately.

## Install in Claude Code

```text
/plugin marketplace add PiAPI-1/piapi-plugin
/plugin install piapi@piapi-plugins
```

In Claude clients supporting custom marketplaces, add this repository URL. Availability depends on the client and workspace policy. This repository does not imply approval or listing in the Anthropic directory.

Connect PiAPI and complete browser OAuth. A PiAPI account is required. Paid generation requires balance and follows account spending settings. No API keys or passwords belong in this repository.

## Capabilities

Five skills cover mixed requests, image creation/editing, video, music and 3D. Live MCP tools provide prices, account summary and task results. The backend remains hosted at https://piapi.ai/mcp/studio.

Try: “Quote a square watercolor image of a mountain lake with PiAPI. Do not generate yet.”

## Layout and submission

- `.claude-plugin/marketplace.json`: marketplace index.
- `plugins/piapi/.claude-plugin/plugin.json`: plugin manifest.
- `plugins/piapi/.mcp.json`: remote MCP connection.
- `plugins/piapi/skills/`: workflow instructions.

For directory submission select this repository and subdirectory `plugins/piapi`. Disclose generation capabilities accurately. Publication requires review under the applicable directory policies.

## Validation

```sh
claude plugin validate ./plugins/piapi
claude plugin validate .
```

[Guide](https://piapi.ai/mcp/guide) · [Privacy](https://piapi.ai/privacy-policy) · [Terms](https://piapi.ai/terms-and-conditions)

Contact: contact@piapi.ai

Only public client configuration and instructions belong here. Do not commit credentials, user data or backend source.
