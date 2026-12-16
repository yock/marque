# Issue tracker: Gitea

Issues and specs for this repo live as Gitea issues on `gitea.yock.dev`, repo `yock/marque`. Use the [`gt`](https://gitea.com/gitea/cli) CLI for all operations.

**Always pass `--user yock`** (the developer's account, user `yock`; the orchestrator's is under Conventions). Without `--user`, `gt` acts as the instance's active account, whichever was last switched to. `gt` infers the repo from the `origin` remote when run inside a clone; pass `-R yock/marque` when running elsewhere.

## Conventions

- **Orchestrator identity**: --user yockbot
- **Create an issue**: `gt issue create --user yock --title "..." --body-file body.md`. Write multi-line bodies to a file first. Add `--label <label>`, once per label, to label at creation.
- **Read an issue**: `gt issue view <number> --user yock --comments`. For machine-readable, raw-markdown output: `gt issue view <number> --user yock --json number,title,body,labels,assignees,state` and `gt issue comment list <number> --user yock --json body`; for the API itself, `gt api --user yock 'repos/{owner}/{repo}/issues/<number>'` and `.../issues/<number>/comments`.
- **List issues**: `gt issue list --user yock --state open --label "<label>" --limit 1000 --json number,title,body,labels,assignees` (`--limit` is 30 by default and 1000 at most; `--page` takes the next page).
- **Make an issue a sub-issue of a parent**: Gitea has no sub-issues. Put `Part of #<parent>` at the top of the child body.
- **Blocking**: Gitea's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gt issue edit <child> --user yock --add-blocked-by <blocker>` (the `#number`, not a database id), or `--blocked-by <blocker>` on **Create an issue**. Don't also write a `Blocked by` line in the body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gt api --user yock 'repos/{owner}/{repo}/issues/<n>/dependencies' | jq '[.[] | select(.state == "open")] | length'` (0 means startable). The endpoint lists closed blockers too, so always filter on `state`.
- **Comment on an issue**: `gt issue comment <number> --user yock --body-file body.md`. Write multi-line bodies to a file first.
- **Apply / remove labels**: `gt issue edit <number> --user yock --add-label "<label>"` / `--remove-label "<label>"`. A label must exist on the repo first: `gt label create "<label>" --user yock --color <hex>`.
- **Close**: `gt issue close <number> --user yock`. Post the explanation first with **Comment on an issue**, then close; `--comment "<text>"` takes a short closing comment inline.
- **Pull requests**: `gt pr create`, `gt pr view <number>`, `gt pr merge <number>`, etc. Gitea shares one index sequence between issues and PRs (like GitHub), so `#42` refers to exactly one of them.

File issues only into `yock/marque`. Never file into `mattpocock/skills` (the repo these skills come from).

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external pull requests as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues:

- **Read a PR**: `gt pr view <number> --user yock` and `gt pr diff <number> --user yock` for the diff.
- **List external PRs for triage**: `gt pr list --user yock --state open --json number,author,title`, then keep only PRs whose author is not a repo collaborator/owner.
- **Comment / label / close**: `gt pr comment`, `gt pr edit --add-label`/`--remove-label`, `gt pr close`.

## When a skill says "publish to the issue tracker"

Create a Gitea issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gt issue create --user yock --label wayfinder:map --title "..." --body-file map.md`.
- **Child ticket**: an issue with `Part of #<map>` at the top of its body (see **Make an issue a sub-issue of a parent**). Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open children (`gt issue list --user yock --state open --limit 1000 --json number,body`, keeping those whose body starts `Part of #<map>`), drop any with an open blocker (see **Count open blockers**) or an assignee; first in map order wins.
- **Claim**: `gt issue edit <n> --user yock --add-assignee yock`, the session's first write.
- **Resolve**: `gt issue comment <n> --user yock --body "<answer>"`, then `gt issue close <n> --user yock`, then append a context pointer (gist + link) to the map's Decisions-so-far.
