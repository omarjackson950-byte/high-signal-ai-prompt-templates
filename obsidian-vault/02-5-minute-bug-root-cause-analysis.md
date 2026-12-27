---
id: lm_02_bug_rca
title: 5-Minute Bug Root-Cause Analysis
category: "Coding & Debugging"
tags: [debugging, rca, errors]
variables: [stack, expected, error, code]
favorite: false
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# 5-Minute Bug Root-Cause Analysis

Help me isolate the true root cause before writing any patch.

- **Stack:** {{stack:Node.js + TypeScript}}
- **Expected:** {{expected}}
- **Actual / Stack trace:**
{{error}}
- **Relevant snippet:**
```
{{code}}
```

Return:
1. Top 3 ranked hypotheses with confirming/falsifying evidence
2. The single fastest diagnostic command or log line to run first
3. Minimal root-cause fix once confirmed
