# OpenClaw Skills project instructions

**Agent work split:** Antigravity first, then Codex; spend Claude tokens only when all of those are out. When Antigravity runs out of quota on one Google account, Claude switches Antigravity to the next subscribed account itself and carries on without waiting: sign Antigravity out, start its Google sign-in, complete it in the browser profile already signed in to that account, approve, and continue the work. Move to Codex only after every subscribed Antigravity account is out. Antigravity and Codex build; Claude orchestrates and reviews. Any Claude session starts on Sonnet and moves to Opus only when the task needs it.

This repository distributes public, installable OpenClaw skill bundles. Everything under `skills/<slug>/` may ship to end users through ClawHub.

- Keep each skill self-contained, portable, and free of private paths, account names, credentials, machine-local configuration, and unpublished material.
- Preserve the required skill layout and valid allow-listed frontmatter.
- Treat runtime configuration as external to the installed bundle; never commit secrets or user-specific state.
- Validate any changed skill and review its public documentation, references, assets, and release metadata as one distributable unit.
- Publishing is user-gated: do not activate workflows, publish to ClawHub, create or push release tags, commit, or push unless explicitly requested.
- Keep clone-required policy in this committed `AGENTS.md` and the public bundle docs. Optional user-level shared policy may add stricter local rules, but the repository never depends on a private shared core.
