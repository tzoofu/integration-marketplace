# Claude via the local Claude Code CLI (`claude -p`)

- **category**: ai-llm
- **provider**: Anthropic (Claude Code CLI, the user's own login)
- **reusable**: yes — a ten-line wrapper for any local/personal tool on a machine that already has Claude Code signed in.
- **docs**: https://docs.anthropic.com/en/docs/claude-code/cli-reference

A local script or dashboard gets an LLM reply by running `claude -p "<prompt>"` as a subprocess and reading stdout. It uses the CLI's existing login, so there is no API key to store, rotate or leak. Reach for it in single-user tools on a developer machine; not for servers or multi-user apps.

## Playbook

### Prerequisites
- Claude Code installed and signed in on the machine (`claude` on `PATH`).

### Setup steps
1. Build the full prompt in your code (instructions + user text); `-p` takes one string.
2. Run from a neutral directory (the temp dir) so the CLI doesn't load a project's `CLAUDE.md`, memory or tools.
3. Put a timeout on it and handle a missing binary.
4. Show a "thinking" state while it runs; replies take a few seconds.

### Core pattern
```python
import subprocess, tempfile

INSTRUCTIONS = ("Reply in the user's language, at most 20 words, plain text, no markdown.")

def ask_claude(message: str, timeout: int = 120) -> str:
    prompt = f"{INSTRUCTIONS}\n\nUser: {message}"
    try:
        r = subprocess.run(["claude", "-p", prompt], capture_output=True, text=True,
                           timeout=timeout, cwd=tempfile.gettempdir())
    except FileNotFoundError:
        return "Claude CLI not found"
    except subprocess.TimeoutExpired:
        return "Claude took too long"
    if r.returncode != 0:
        return (r.stderr or "Claude CLI error").strip()[:200]
    return r.stdout.strip() or "…"
```

### Env vars
None. The CLI's own login is used.

### Gotchas
- Pass the prompt as an argv element (list form, no `shell=True`), never by string-building a shell command: user text then can't inject shell syntax.
- `cwd` matters: run inside a project and the CLI picks up that project's instructions and context, which changes answers and leaks file context into the prompt.
- Each call is a fresh session with no memory. Put any needed history in the prompt yourself.
- Check `returncode` instead of showing stderr as the answer; an auth-expired message would otherwise appear as the "reply".
- Usage counts against the signed-in account's plan limits; this is for personal tools, not for serving other users.
- For tools or structured output, add `--output-format json` and parse it, or switch to the API.

### Playbook confidence: medium
Extracted from one real implementation; the error handling above is a hardened version of it.

## Adoption
Used in **1** repo in this marketplace (a local Python CLI/dashboard).
