# Tracker snippet: Gitea

Gitea issues through the `gt` CLI. Checked against a live tracker, its writes by dry run. Paste the bullets that fill a gap into the project's Conventions; `<owner>/<repo>` and `<login>` are the project's.

The scripts address it as `--backend gitea --repo <owner>/<repo>`: every call is `gt api`, as `gt`'s active account on the instance, which `gt` takes from the clone's remote or its default host. Choosing that account is the developer's business, and Marque never switches it. The commands below carry `--user <login>`, which picks the account they act as; Marque runs them as the doc writes them. Gitea shares one index sequence between issues and PRs, so `#42` names exactly one of them.

- **List by label**: `gt issue list --user <login> --state open --label "<label>" --limit 1000 --json number,title,body,labels,assignees`.
- **Read an issue**: `gt issue view <number> --user <login> --comments`; for raw markdown, `gt issue view <number> --user <login> --json body` and `gt issue comment list <number> --user <login> --json body`, or `gt api --user <login> 'repos/<owner>/<repo>/issues/<number>'` and `.../issues/<number>/comments`.
- **Parent**: the body's top line `Part of #<parent>` (Gitea has no sub-issues).
- **Blocking**: Gitea's native issue dependencies: `gt issue edit <child> --user <login> --add-blocked-by <blocker>` (the `#number`). An unblocked ticket has every blocker closed.
- **Count open blockers**: `gt api --user <login> 'repos/<owner>/<repo>/issues/<number>/dependencies' | jq '[.[] | select(.state == "open")] | length'` (the endpoint lists closed blockers too; 0 means startable).
- **Assign / unassign**: `gt issue edit <number> --user <login> --add-assignee <login>` / `--remove-assignee <login>`.
- **Comment**: `gt issue comment <number> --user <login> --body-file <path>`.
- **Apply / remove labels**: `gt issue edit <number> --user <login> --add-label "<label>"` / `--remove-label "<label>"`.
- **Close**: post the resolution with **Comment**, then `gt issue close --user <login> "$MARQUE_ISSUE"`. The close probe: `gt api --user <login> repos/<owner>/<repo>/issues/$MARQUE_ISSUE | jq -e '.state == "closed"'`.
- **Open a PR**: `gt pr create --user <login> --head marque-<number> --base <target> --title "<title>" --body-file <path>`, the body carrying `Closes #<number>`.
- **Merge a PR**: `gt pr merge --user <login> <number>` (add `--squash` to match the project's merge style).
- **Read PR approval**: `gt api --user <login> 'repos/<owner>/<repo>/pulls/<number>/reviews' | jq '[.[] | select(.state == "APPROVED")] | length > 0'` — Gitea has no one-approval verdict, so count the approved reviews.
