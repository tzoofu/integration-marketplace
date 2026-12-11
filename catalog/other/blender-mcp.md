# Blender MCP (Blender Lab)

- **category**: other
- **provider**: Blender Lab / Anthropic MCP
- **reusable**: yes — the setup is per machine, not per project.
- **docs**: https://www.blender.org/lab/mcp-server/

Lets Claude inspect and edit the open Blender scene by running Python inside Blender. Reach for it to make custom 3D models that no free asset pack covers.

## Playbook

### Prerequisites
- Blender, free from blender.org. Sources disagree on the minimum version (4.2 vs 5.1), so use 5.1 or newer.
- Claude Desktop, or another MCP client plus Git and `uv`.

### Setup steps
1. Open the MCP Server page (docs link) next to Blender and drag its install link into Blender **twice**: first adds the Blender Lab extension repository, second installs the MCP add-on. If asked, allow online access in Preferences → System → Network.
2. In Blender: Edit → Preferences → Add-ons → MCP → **Start MCP Bridge Server** (port 9876). Optionally turn on Auto Start.
3. Claude Desktop: add the **Blender** connector published by Blender Lab.
4. Claude Code instead: clone the server and register it (see Core pattern).
5. Keep Blender open and prompt, for example "make a blocky corner store with a red sign".

### Core pattern
Claude Code registration, adapted from a third-party Claude Desktop config; untested:
```bash
git clone https://projects.blender.org/lab/blender_mcp.git
claude mcp add blender -- uv --directory "$PWD/blender_mcp/mcp" run blender-mcp
```

### Env vars
None.

### Gotchas
- Synthesized, not from a working implementation: Blender's own pages could not be read, so steps come from [Claude Academy](https://academy.claude.com/tutorials/using-the-blender-connector-in-claude) and a [third-party guide](https://github.com/hsuehyt/blender-claude-mcp). Check the official page first.
- Model-written Python runs with Blender's full permissions and can read and write your files. Save often, keep production files away, read code before it runs.
- Only one Blender MCP add-on can use port 9876; disable community ones.
- Tools stop responding when Blender is closed.
- No asset library or AI model generation is included.

### Playbook confidence: low

## Adoption
Used in **0** repo(s) in this marketplace. Added ahead of first use.
