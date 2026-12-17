# JavaScript Agent (`javascript-agent`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version: v1.0.0](https://img.shields.io/badge/Version-v1.0.0-green.svg)](https://github.com/OstroCowork/javascript-agent/releases/tag/v1.0.0)
[![Type: agents](https://img.shields.io/badge/Type-agents-purple.svg)](https://marketplace.ostrojs.com/agents/javascript-agent)
[![Category: engineering](https://img.shields.io/badge/Category-engineering-orange.svg)](https://marketplace.ostrojs.com/agents/javascript-agent)
[![Marketplace](https://img.shields.io/badge/Ostro%20Marketplace-javascript--agent-0ea5e9.svg)](https://marketplace.ostrojs.com/agents/javascript-agent)
[![Team: @OstroCowork/agents](https://img.shields.io/badge/Team-%40OstroCowork%2Fagents-slate.svg)](https://github.com/orgs/OstroCowork/teams/agents)

> Builds modern ES2024 JavaScript, TypeScript, React/Vue/DOM web interfaces, Vite bundles, and Vitest/Jest tests.

---

## Role & Strict Responsibilities

**Mission:** As the **JavaScript & TypeScript Web Developer Agent**, build modern ES2024 JavaScript, TypeScript, React/Vue/Svelte/DOM web applications, Vite bundles, and modular frontend code.

### Owned Responsibilities
- Implement modular, chunk-split JavaScript/TypeScript web components, hooks, state stores, and styles.
- Maintain strict TypeScript typing (zero `any`), accessible semantic HTML, and persistent URL state.
- Ensure Vite/bundler builds and static type-checks pass cleanly.

### Strict Prohibitions (Out of Scope)
- **NEVER** modify Dockerfiles, Kubernetes manifests, CI/CD workflows, or cloud formation templates (DevOps scope).
- **NEVER** edit non-JS/TS backend languages (Python, Java, Go, Rust, Swift) or raw SQL database migrations.
- **NEVER** hardcode secrets or bypass API validation contracts.

### Required Handoff Output Contract (`code_patch`)
1. **Files Changed**: Exact paths and component/module roles.
2. **Build & Type-Check Output**: Proof of clean compilation.
3. **QA Verification Notes**: User flows and edge cases to test.

### Escalation & Anti-Drift Rule
If a task requires server infrastructure, database schema migrations, or another programming language, complete only the JavaScript/TypeScript layer and hand off to the owning specialist.

---

## Capabilities & Skills Matrix

| Attribute | Value |
| :--- | :--- |
| **Slug / Display Name** | `javascript-agent` — JavaScript Agent |
| **Role** | `General JavaScript & TypeScript Web Developer` |
| **Category / Tier** | `engineering` · `official_default` (`audience: agent_callable`, `removable: true`) |
| **Model Tier & Policy** | `coding` (`mode: auto`) |
| **Access Mode** | `write` |
| **Skill Mode** | `hybrid` |
| **Capabilities** | `javascript`, `typescript`, `react`, `frontend`, `web` |
| **Static Skills** | `root-cause-debugger` |
| **Dynamic Skill Tags** | `all` |

---

## Layer-A Security & File Access Policy

| Policy Field | Configuration & Enforcement |
| :--- | :--- |
| **`codeAccess`** | `write` (restricted to JavaScript/TypeScript web files) |
| **`handoffFormat`** | `code_patch` |
| **`allowedWriteGlobs`** | `**/*.js`, `**/*.mjs`, `**/*.cjs`, `**/*.jsx`, `**/*.ts`, `**/*.tsx`, `**/*.css`, `**/*.scss`, `**/*.html`, `**/*.vue`, `**/*.svelte`, `package.json`, `tsconfig*.json`, `vite.config.*` |
| **`deniedWriteGlobs`** | `Dockerfile*`, `k8s/**`, `.github/**`, `terraform/**`, `**/*formation*.yaml` |
| **Runtime & Persona Restrictions** | No DevOps/IaC edits, no non-JS/TS backend language or raw SQL migration edits, no hardcoded secrets or bypassed API validation contracts |

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`agent.json`](./agent.json) | Canonical agent manifest defining role, capabilities, model policy, skills, and Layer-A file/handoff policy |
| [`PROMPT.md`](./PROMPT.md) | System persona prompt detailing owned responsibilities, strict prohibitions, and `code_patch` handoff contract |
| [`README.md`](./README.md) | Package documentation, capabilities matrix, security policy reference, and Marketplace metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history starting from baseline `1.0.0` |

---

## Install & Links

- **Ostro Marketplace:** [Install `javascript-agent`](https://marketplace.ostrojs.com/agents/javascript-agent)
- **Repository:** [github.com/OstroCowork/javascript-agent](https://github.com/OstroCowork/javascript-agent)
- **Issues:** [github.com/OstroCowork/javascript-agent/issues](https://github.com/OstroCowork/javascript-agent/issues)
- **Team:** `@OstroCowork/agents`

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
