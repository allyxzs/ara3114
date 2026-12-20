# 🪝 ARA 3114 · Process Guardian · Webhooks

![ARA 3114](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Don't call us — we'll call you

## What it does
A webhook is a simple, powerful idea: when something happens, one system sends an HTTP message to another system's address. It is how the modern web taps you on the shoulder instead of making you ask 'anything yet?' forever.

Searchable field facts, a quiz with a saved score, favourites, notes and an interactive challenge (Webhook payload tester). Full interface in English, Portuguese and Spanish, with a saved language preference. Everything is stored only in your browser (localStorage).

## Run it
Open `index.html` in any browser. No build, no account, no server. Repository: https://github.com/allyxzs/ara3114

## Tests
`node tests/run.mjs`

## Limits
A small curated fact set for learning and play, not a complete reference. The interactive tool is a local simulation in your browser: it does not connect to real services, accounts or credentials, and does not automate anything outside this page. Scores, favourites and notes live in this browser only and disappear if site data is cleared. CI and GitHub Pages are not claimed as live. If `.github/workflows/` is present in this repository, check the Actions tab for its status; if it is absent, that publication route was refused by the GitHub integration and remains a pending item. This README does not claim a live page.

MIT · ARA 31xx · Family hub: https://github.com/allyxzs/ara3199
