# Changelog

All notable changes to Coreboard are documented here in sequence.

## 1. Rebrand Application to Coreboard (2026-12-31)

- Renamed application brand strings from "SaaS Admin and Workspace" / "Remix SaaS admin dashboard" / "Loam" to **Coreboard** across `index.html`, `metadata.json`, `package.json`, `css/tokens.css`, `css/app.css`, and all `js/*.js` modules.
- Renamed global JavaScript namespaces and view registries: `LoamStore` → `CoreboardStore`, `LoamUI` → `CoreboardUI`, `LoamAI` → `CoreboardAI`, `LoamApp` → `CoreboardApp`, `LoamLanding` → `CoreboardLanding`, and `LOAM_VIEWS` → `COREBOARD_VIEWS`.
- Updated `STORAGE_KEY` from `workspace.admin.v2` to `coreboard.admin.v2` and placeholder admin emails from `@workspace-admin.example` to `@coreboard.example` (preserving the remote avatar image URL).
- Renamed all DOM container, modal, and form element IDs from `loam-*` to `coreboard-*` and matching CSS `@keyframes` from `loam*` to `coreboard*`.
- Updated the welcome landing page headline, lead copy, footer label, and dynamic document titles to **Coreboard**.
