# bstack marketplace

A one-plugin marketplace for [bstack](./bstack): rigorous agent workflows for coding agents. Fewer lines of code, at higher quality, with the evidence attached. It runs on Claude Code, Codex, Cursor, GitHub Copilot and other harnesses.

## Install

**Claude Code:**

```bash
/plugin marketplace add binarystride/bstack
```

```bash
/plugin install bstack@bstack
```

**Codex:**

```bash
codex plugin marketplace add binarystride/bstack
```

```bash
codex plugin add bstack@bstack
```

**Cursor** reads either manifest. Add this repo as a marketplace and install `bstack`.

**Antigravity.** Install or update the shared plugin with `agy plugin install https://github.com/binarystride/bstack/tree/main/bstack`.

**GitHub Copilot, VS Code, Kiro, ChatGPT** read the [Agent Plugins](https://agent-plugins.org/) standard. Point your client at this repo and install the plugin from the `bstack/` directory.

## Team install

Commit this to your repository's `.claude/settings.json`. Claude Code and VS Code read it.

```json
{
  "extraKnownMarketplaces": {
    "bstack": {
      "source": { "source": "github", "repo": "binarystride/bstack" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "bstack@bstack": true }
}
```

After a teammate trusts the folder, Claude Code adds the marketplace and loads bstack without an install step. VS Code offers the plugin on the first chat message. Codex and Cursor users install it once with the commands above.

Keep your team's own rules in the repository: `AGENTS.md` for rules that always apply, and repository skills for procedures. bstack reads them. Both `/review` and `/review --quick` follow your root `REVIEW.md` and the `AGENTS.md` files from the root down to each changed file.

## Layout

```text
.claude-plugin/marketplace.json   Claude Code marketplace
.cursor-plugin/marketplace.json   Cursor marketplace
.agents/plugins/marketplace.json  Codex marketplace
bstack/
  plugin.json                     Agent Plugins manifest
  .claude-plugin/plugin.json      Claude Code manifest
  .cursor-plugin/plugin.json      Cursor manifest
  skills/                         the shared skills
  agents/                         Antigravity review subagents
  claude-agents/                  Claude Code review subagents
  docs/guide/                     the walkthrough
```

## License

MIT. bstack started as a portable build of [poteto's pstack](https://github.com/cursor/plugins/tree/main/pstack), which is MIT licensed, and much of its text still comes from pstack. Shared design and simplification guidance also adapts Matt Pocock's and Addy Osmani's skills. The copyright notices and permission terms are in [`LICENSE`](./LICENSE).
