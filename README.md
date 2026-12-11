> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/surgical-coder)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/surgical-coder/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🔪 surgical-coder

**Keeps a coding agent's changes small and on-task, and scores each diff for scope creep. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/surgical-coder)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/surgical-coder?style=social)](https://github.com/milad-ahmd/surgical-coder)
![Category](https://img.shields.io/badge/category-Agent%20Productivity-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/surgical-coder/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- surgical-coder
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/surgical-coder /tmp/surgical-coder
mkdir -p ~/.claude/skills && cp -r /tmp/surgical-coder/skills/surgical-coder ~/.claude/skills/
```

**Per project:** copy `skills/surgical-coder` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/surgical-coder/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Keep your changes minimal
How much scope creep is in this diff
```

The full workflow, rules and output format are in [`SKILL.md`](skills/surgical-coder/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
