## Agent skills

### Issue tracker

Issues live in Gitea (gitea.yock.dev, yock/marque) via the `gt` CLI as the developer's account, `--user yock`; the orchestrator acts as `--user yockbot` (see **Orchestrator identity** in `docs/agents/issue-tracker.md`).

### Triage labels

Default vocabulary: needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`. See `docs/agents/domain.md`.
