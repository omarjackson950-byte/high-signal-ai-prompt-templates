---
id: lm_29_data_table_clean
title: "Unstructured Notes to Clean CSV / Markdown Table"
category: "Research & Synthesis"
tags: [data, csv, formatting]
variables: [columns, raw_text]
favorite: false
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# Unstructured Notes to Clean CSV / Markdown Table

Extract structured rows from the messy text below into BOTH a Markdown table and a clean CSV block.

Columns: {{columns:Name, Category, Price, Key Feature, Notes}}
Missing values should be marked `N/A`—never invent data.

Raw text:
{{raw_text}}
