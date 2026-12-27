---
id: lm_10_chrome_ext_audit
title: "Chrome Extension MV3 Privacy & Permission Audit"
category: "Coding & Debugging"
tags: [chrome-extension, mv3, privacy, security]
variables: [target_sites, manifest]
favorite: false
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# Chrome Extension MV3 Privacy & Permission Audit

Audit this Manifest V3 `manifest.json` and script summary for Chrome Web Store review compliance and least-privilege privacy.

Flag:
1. Over-broad `host_permissions` or unused permissions
2. CSP / inline script issues
3. Content-script CSS leakage or DOM fragility on {{target_sites:ChatGPT, Claude}}

Manifest:
```json
{{manifest}}
```
