# Project Board

This is a living working-memory document for this repository.
It is intentionally lightweight. Humans and coding agents should update it when useful discoveries, ideas, plans, optimizations, problems, or follow-up work arise during normal development.
Do not turn this into a duplicate issue tracker or a dump of temporary thoughts.

## Inbox

Quick captures that still need classification.

## Ideas & Opportunities

Potential improvements, features, optimizations, or architectural ideas.

## Discoveries & Tips

Useful technical discoveries, undocumented behavior, shortcuts, implementation tricks, platform behavior, or reusable knowledge discovered while working.

## Experiments / Investigations

Things worth testing or researching before deciding whether to implement them.

## Open Questions

- [ ] Before deploying the 2026-12-12 upstream source candidate, validate the PDS 0.5.27 to 0.6.0 upgrade with the independent Torah AppView, isolated data, and backup/restore evidence. The source merge changes no live image, database, account policy, or service.
- [ ] Review the existing Torah signup-policy difference during integrated acceptance: `torah-social/install.sh` still writes the legacy `PDS_INVITE_REQUIRED=false` setting. Upstream now honors that setting with a deprecation warning and defaults ordinary PDS installs to required invites. The source sync preserves the existing Torah behavior and all upstream warnings; registration acceptance and abuse controls remain a product gate.

Important unresolved questions or uncertainties.

## Planned / Todo

Concrete work that is worth doing but is not part of the current task.

- [ ] Reconcile `main` and `codex/torah-social-runtime-repair` in a separate upstream synchronization. On 2026-11-22, runtime head `a19c0bb` was 34 commits ahead and 4 behind `main`; `main` is not the maintained Torah deployment branch. Target operational Torah fixes at runtime until that reconciliation is reviewed.

Use Markdown checkboxes where useful:

- [ ] Example item

## Done

- [x] Prepare a history-preserving upstream synchronization candidate on `recovery/torah-pds-sync-20261212-4e3ffb32` (2026-12-12): merge official `bluesky-social/pds` main `bd7e82a70ec9042a962256d83493fd294fc76726` into maintained Torah source `02429f4f0f0f953f6d0ecf9844cba6d8431a748d`, retaining both lineages. The only conflict was independently added `AGENTS.md`; both complete guidance sections are retained. Custom Torah installer, isolation, DID routing, Caddy preservation helper, and test files remain byte-identical. The accepted [post-merge Caddy CI](https://github.com/davidpovarsky/pds/actions/runs/44978199790) is reusable for unchanged behavior; it is not a PDS 0.6.0 runtime or deployment result. Reconciliation with the fork default branch and production acceptance remain open.

Completed items that are still useful to retain because they document an important decision, discovery, or implementation.

- [x] Recover public HTTPS and prevent installer reruns from deleting shared Caddy routes (2026-11-22, commit `4e502575`). The primary-interface bind avoids the Tailscale Serve collision; the helper preserves the PDS DID route and other sites. [Preservation CI](https://github.com/davidpovarsky/pds/actions/runs/44977714587) passed 12 regression tests and real Caddy validation. A live dry-run found no further change necessary, and the web/PDS/AppView endpoints returned HTTP 200. Operational commands and rollback behavior are in `torah-social/README.md`.

Example:

- [x] Example improvement
  - Implemented: YYYY-MM-DD
  - Commit/PR: ...
  - Notes: ...

## Archive

Older completed/superseded items that still have historical value.
