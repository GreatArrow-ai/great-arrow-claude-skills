# Great Arrow Workspace

Claude plugin for the [GreatArrow.ai](https://www.greatarrow.ai) connector.
It carries the connector entry (`.mcp.json`, the remote endpoint) and three
skills:

- **great-arrow-daily-brief**: answers "what needs me today?" or "good morning"
  from the Great Arrow Today snapshot.
- **great-arrow-workspace-memory**: searches workspace sources before
  answering, cites the returned links, and turns manual follow-through into
  cards.
- **great-arrow-capture-decisions**: saves a decision the user asks to keep,
  after checking for an existing note.

## Install

Install Great Arrow from <https://www.greatarrow.ai/install>: it connects Claude
Code, Claude Desktop, Claude on the web and the other supported AI apps. The
remote MCP endpoint is `https://www.greatarrow.ai/api/mcp`.

To install the plugin itself in Claude Code:

```text
/plugin install great-arrow-workspace --marketplace GreatArrow-ai/great-arrow-claude-skills
```

Try prompts such as:

- "What did we decide about the mobile release?"
- "Remember that the public beta remains invite-only."
- "Track the steps I need to complete in the Anthropic portal."

The skill should remain inactive for general questions unrelated to the user's
workspace.

## Support

`support@greatarrow.ai` |
[Support](https://www.greatarrow.ai/support) |
[Privacy](https://www.greatarrow.ai/legal/privacy)
