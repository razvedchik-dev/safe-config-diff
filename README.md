# 🔒 safe-config-diff

**Offline, zero-dependency semantic diff for JSON, YAML, and `.env` files — packed into a single HTML file.**

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://razvedchik-dev.github.io/safe-config-diff/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![Demo](screenshot.png)

## Why?
1. **Security:** Pasting production `.env` files with API keys into random online diff tools is dangerous.
2. **No Noise:** Standard line-by-line diffs break when keys are reordered.
3. **Cross-format:** Compare a flat `.env` or `YAML` directly against `JSON`.

**safe-config-diff** runs 100% locally in your browser. Zero network requests, zero tracking, zero build steps.

## ✨ Features
- **🧠 Semantic Diff:** Ignores key order and whitespace — shows only actual value changes.
- **🔄 Cross-Format Comparison:** Compare `.env`, YAML, and JSON side by side.
- **🕵️ Safe Screenshot Mode:** One-click blur for raw configs and automatic password masking (`••••••••`) before sharing screenshots.
- **🔢 Type Normalization:** Treat `"8080"` and `8080` as equal.
- **📋 Instant Export:** Copy the diff as Markdown or JSON.
- **📦 True Single-File:** Download `index.html` and run it offline anytime.

## 🚀 How to use
1. Open the **[Live Demo](https://razvedchik-dev.github.io/safe-config-diff/)**.
2. Paste your configs on the left and right.
3. Check **Mask secrets** before taking a screenshot to share with your team.
