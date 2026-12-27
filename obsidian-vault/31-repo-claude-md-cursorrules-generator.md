---
id: lm_31_claude_md
title: "Repo CLAUDE.md / .cursorrules Generator"
category: "System Prompts & Rules"
tags: [claude-code, cursor, system-prompt]
variables: [project_name, stack, commands, rules]
favorite: true
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# Repo CLAUDE.md / .cursorrules Generator

Write a crisp, under-80-line `CLAUDE.md` for **{{project_name}}**.

- **Stack:** {{stack:TypeScript, Node.js}}
- **Commands (build / test / lint):** {{commands:npm test}}
- **Hard rules:** {{rules:strict types, no new deps without approval, verify tests pass after every change}}

Every line must be actionable and repo-specific—zero generic fluff.
