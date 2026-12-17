# Changelog

All notable changes to `javascript-agent` (**JavaScript Agent**) are documented in this file.

## 1.0.0

- Initial baseline release of **JavaScript Agent** (`javascript-agent`).
- Configured **General JavaScript & TypeScript Web Developer** persona (`PROMPT.md`) for ES2024 JavaScript, strict TypeScript, React/Vue/Svelte/DOM web interfaces, Vite bundles, and Vitest/Jest tests.
- Set execution profile to `write` mode (`coding` model tier, `auto` policy) with `code_patch` handoff contract and static skill `root-cause-debugger`.
- Enforced Layer-A file access policy restricting writes to JS/TS/web files and frontend bundler configs while blocking DevOps/IaC paths.
