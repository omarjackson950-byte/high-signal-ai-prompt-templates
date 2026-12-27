---
id: lm_38_agent_handoff
title: Coding Agent Session Handoff Prompt
category: "System Prompts & Rules"
tags: [agentic, handoff, workflow]
variables: [feature_name]
favorite: false
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# Coding Agent Session Handoff Prompt

Before we end this session, write a compact `HANDOFF.md` for the next coding session:
- Exact files modified and why
- Current test/build status
- What is done vs remaining (ordered checklist)
- Known gotchas or decisions already settled for {{feature_name}}
