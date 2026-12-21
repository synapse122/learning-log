# Learning log
## 2026-12-19: Set up the Mac
## 2026-12-19: Set up the desktop(WSL2, Docker, VS Code, Ollama)
## 2026-12-19: Connected Mac to desktop over Tailscale + Remote-SSH
## 2026-12-19: First ServiceNow SDK app (hello-now-sdk)
- Scaffolded a Fluent (TypeScript) app with `now-sdk init`, added a hello-world business rule, built and installed it to my PDI.

## 2026-12-20/21: Git hygiene + Contract Tracker, first feature PR
**Git**
- Gave `hello-now-sdk` its first commit and pushed it; put `user-management` and `scheduled-tasks` under git and on GitHub.
- Learned: working tree → `git add` (staging) → `git commit` (local history) → `git push` (GitHub). `.gitignore` keeps out `node_modules/`, `dist/`, `.now/`.
- Feature-branch workflow: `main` stays known-good; work happens on `feature/...`; a pull request merges it. Merged my first PR (#1).

**Design before code**
- Wrote `DESIGN.md` before any code. Rejected a custom contract table because OOB `ast_contract` already exists: reuse the platform, build only the gaps.
- Data model: Contract (`ast_contract`) → Contract Lines; Procurement Request (extends `task`, type Purchase/Renewal) → Quotes; Line Decisions (renew/adjust/cancel) → Impact Tasks.
- Decisions: sequential approvals (owner → BU head → Contract Mgmt Office → Finance), approver groups not people, one renewal per contract, a renewal creates a new contract that points at the previous one.

**ServiceNow SDK / Fluent**
- `Table({ augments: 'ast_contract' })` adds columns to a table owned by another scope; those columns must carry the scope prefix.
- Related lists on an OOB form: add `sys_ui_related_list_entry` records to the platform's existing container. Never create a new container, which replaces the OOB lists.
- A scripted `sys_relationship` ("Contract History") walks the previous-contract chain back to the first contract, with a hop cap and loop guard.
- Demo data uses `Record({ $meta: { installMethod: 'demo' } })`.
- Fluent files are declarative: no loops, `let` or type annotations.
- `src/fluent/generated/keys.ts` maps each `$id` to a sys_id. Always commit it, or the next build creates duplicates.

**Next time**
- Merge the `chore/keys-file` PR if it isn't merged yet.
- Link GitHub to Claude (connect-github + Claude GitHub App on selected repos) so Claude can push branches and open PRs.
- Next branch: `feature/procurement-request` (request table extending `task`, plus Quotes).
