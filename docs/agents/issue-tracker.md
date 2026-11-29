# GitHub Issues

Issues and specs live on this clone's `origin`, [aureliushq/skills](https://github.com/aureliushq/skills/issues). Use `--repo aureliushq/skills` for `gh issue`, `gh label`, and `gh pr` commands. For `gh api`, use endpoints under `repos/aureliushq/skills/`. These explicit targets apply even when the CLI defaults to the fork's parent.

## Working with issues

| Operation | Command |
| --- | --- |
| Publish an issue or spec | `gh issue create --repo aureliushq/skills --title "..." --body-file <file>` |
| Fetch an issue and its discussion | `gh issue view <number> --repo aureliushq/skills --json number,title,body,labels,comments` |
| List open issues | `gh issue list --repo aureliushq/skills --state open --json number,title,body,labels,comments`. Add `--label` to filter. |
| Add or remove a triage label | `gh issue edit <number> --repo aureliushq/skills --add-label <label>` or use `--remove-label`. See the [label mapping](./triage-labels.md). |
| Explain and close an issue | Post the explanation with `gh issue comment <number> --repo aureliushq/skills --body-file <file>`, then run `gh issue close <number> --repo aureliushq/skills`. For scope rejections, add `--reason "not planned"`. |

## Parent issues and blockers

With gh 2.94 or later, use `--parent <parent>` on creation or `--add-sub-issue <child>` when editing the parent. Set dependencies with `--blocked-by <blocker>` on creation or `--add-blocked-by <blocker>` when editing the blocked issue.

On older CLI versions, look up the related issue's numeric database ID with `gh api repos/aureliushq/skills/issues/<number> --jq .id`. Use it in the appropriate request.

- Link a child with `gh api --method POST repos/aureliushq/skills/issues/<parent>/sub_issues -F sub_issue_id=<child-database-id>`.
- Record a blocker with `gh api --method POST repos/aureliushq/skills/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-database-id>`.
- Count open blockers with `gh api repos/aureliushq/skills/issues/<child> --jq .issue_dependencies_summary.blocked_by`. An issue is unblocked when the count is zero.

Where native links are unavailable, add `Part of #<parent>` or `Blocked by: #<blocker>` at the top of the child issue and check each referenced blocker's state.

## Pull requests as a triage surface

**PRs as a request surface: no.**

## Wayfinding

`/wayfinder` tracks a map in one issue labelled `wayfinder:map`. Its body holds notes, decisions so far, and open questions. Link each child to the map and label it by type (`wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, or `wayfinder:task`). If native sub-issues are unavailable, maintain a task list on the map and a parent reference on each child.

Choose the first open child in map order that has no assignee and no open blocker. Claim it with `gh issue edit <number> --repo aureliushq/skills --add-assignee @me`. When resolved, comment with the answer, close the child, and add a summary and link to the map's decisions.
