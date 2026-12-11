# Unreal Engine editor MCP (Claude Code)

- **category**: other
- **provider**: Epic Games (Unreal Engine) / Anthropic MCP
- **reusable**: yes — the setup is the same for any Unreal project.
- **docs**: https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin

Lets Claude Code drive a running Unreal Editor (actors, Blueprints, materials and more) through the editor's own local MCP server. Reach for it to block out and iterate on game levels by prompt.

## Playbook

### Prerequisites
- Unreal Engine from the Epic Games Launcher, with the `ModelContextProtocol` and `AllToolsets` plugins available. Third-party guides say 5.8 or newer.
- Claude Code. A bash shell on PATH (macOS, Linux, or Windows via Git Bash or WSL) for the plugin's SessionStart hook.

### Setup steps
1. Create or open a project (a First Person template gives working movement to start from).
2. Enable the `ModelContextProtocol` and `AllToolsets` plugins and restart the editor.
3. In Claude Code, opened in the project folder: `/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official` (if that marketplace is missing, first `/plugin marketplace add anthropics/claude-plugins-official`).
4. In the editor console: `ModelContextProtocol.StartServer`, then `ModelContextProtocol.GenerateClientConfig ClaudeCode`.
5. Restart Claude Code in the project folder and check `/mcp` lists `unreal-mcp` as connected.
6. Save and commit the project, then prompt in small steps, for example "build a street with two rooms and a light that turns on when I walk in".

### Core pattern
Hand-written `.mcp.json`, if you don't generate it:
```json
{ "mcpServers": { "unreal-mcp": { "type": "http", "url": "http://127.0.0.1:8000/mcp" } } }
```
Optional auto-start, in `<Project>/Saved/Config/<Platform>Editor/EditorPerProjectUserSettings.ini`:
```ini
[/Script/ModelContextProtocolEngine.ModelContextProtocolSettings]
bAutoStartServer=True
ServerPortNumber=8000
ServerUrlPath=/mcp
```

### Env vars
None.

### Gotchas
- Synthesized from provider docs, not from a working implementation; nothing here has been run.
- With only `ModelContextProtocol` enabled the server starts but exposes no tools; `AllToolsets` provides them.
- Localhost is not a trust boundary: any process of the same user can connect. Don't use shared machines or expose the port.
- The toolset can run arbitrary Python inside the editor. Keep per-tool approval on, and commit or shelve before long sessions.
- Each editor instance needs its own port (default 8000).
- The server's plugin lives under the engine's `Experimental` folder; expect changes between versions.
- Make gray boxes fun first, then add art. Free packs: [Kenney](https://kenney.nl/support) (CC0) and [Quaternius](https://quaternius.com/faq.html) (CC0 or its own QAL license, which forbids reselling the assets as assets). Check each download's license file.
- Packs come in different scales: ask to fit every imported model to the player's size.
- For custom models see [blender-mcp.md](blender-mcp.md).

### Playbook confidence: low

## Adoption
Used in **0** repo(s) in this marketplace. Added ahead of first use.
