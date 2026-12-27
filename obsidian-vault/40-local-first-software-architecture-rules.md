---
id: lm_40_privacy_first_rules
title: Local-First Software Architecture Rules
category: "System Prompts & Rules"
tags: [local-first, privacy, architecture]
variables: [app_name]
favorite: false
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# Local-First Software Architecture Rules

When designing or writing code for **{{app_name}}**, enforce these invariants:
- Zero external network calls, zero analytics, zero CDN scripts
- All user data stays in local storage/files with 1-click JSON & Markdown export
- Works 100% offline with vanilla, dependency-light code
- Flag any library or API that violates these rules before using it
