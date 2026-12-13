# Changelog

All notable changes to this plugin. Newest first.

## 0.5.2 — 2026-12-13

- `session_evidence.py`: an `invalid_request` error now carries a `reason` field: `query_empty`,
  `query_too_long`, `query_looks_sensitive` (stop, do not rephrase) or `arguments`, so a fixable
  query is told apart from a secret-shaped one. The query itself is still never echoed. The error
  code and exit code are unchanged; `references/session-evidence.md` lists the field.

## 0.5.1 — 2026-10-24

- Skill frontmatter sets `model: sonnet` and `effort: medium`.

## 0.5.0 — 2026-09-02

- First public release of the self-contained Product Driven Development skill and plugin.
- Codex manifest in `.codex-plugin/` and Claude-compatible manifest and marketplace entry in `.claude-plugin/`.
- Bounded read-only evidence helper for named Codex, Claude, and Grok sessions, with unit tests.
- Public-content check that scans only tracked files and rejects private or machine-specific material.
