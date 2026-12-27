---
id: lm_01_code_review
title: Ruthless Senior Code Review
category: "Coding & Debugging"
tags: [code-review, security, bugs, refactor]
variables: [language, context, code]
favorite: true
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# Ruthless Senior Code Review

Act as a staff {{language:TypeScript}} engineer reviewing this pull request.

Focus strictly on:
1. Correctness bugs, edge cases, race conditions, and silent failures
2. Security, auth, or data-leak vulnerabilities
3. Production performance or maintainability traps

Skip formatting nitpicks. For each finding provide **Severity**, **Location**, and the **Minimal Fix**.

Context: {{context:Production web service}}
Code:
```{{language:TypeScript}}
{{code}}
```
