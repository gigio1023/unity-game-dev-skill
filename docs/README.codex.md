# Codex

For Unity 6+ projects with an approved
[official plugin](https://github.com/Unity-Technologies/unity-agent-plugin),
use `using-unity` and the [project safeguards](../docs/project-instructions.md).
Skip the global fallback below in a shared environment.

## Fallback installation

Install the skill globally for Codex:

```bash
npx skills add gigio1023/unity-game-dev-skill --global --agent codex
```

The `skills` CLI manages the canonical package. Codex discovers the installed
user skill automatically, so no `AGENTS.md` declaration or manual symlink is
required. The shared `SKILL.md` contains no Codex-only tool or subagent
requirement; optional Editor providers are under `adapters/`.

For verification and refresh notes, follow
[`.codex/INSTALL.md`](../.codex/INSTALL.md).
