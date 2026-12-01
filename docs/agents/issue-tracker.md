<!-- repo-setup: schema=1 tracker=github -->
# Issue tracker: GitHub

Issues and specs live as GitHub issues. `gh` infers the repo from this directory and fills in `{owner}/{repo}` itself. Before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner`: in a fork, `gh` can default to the upstream parent.

These commands work from `gh` 2.46 onwards. Sub-issues and blocking go through `gh api`, because the newer `gh issue` flags are missing there.

## Operations

```bash
# Create (use a heredoc for multi-line bodies)
gh issue create --title "..." --body "..." [--label "..."]

# Read
gh issue view <n> --json number,title,body,state,labels,assignees,comments

# List, with --label filters as needed
gh issue list --state open --limit 200 --json number,title,labels,assignees,createdAt,updatedAt

# Update the body (the map's Decisions-so-far), passing the whole new body
gh issue edit <n> --body-file - <<'BODY'
...
BODY

# Comment
gh issue comment <n> --body "..."

# Labels
gh issue edit <n> --add-label "..."
gh issue edit <n> --remove-label "..."

# Close: comment first, then close
gh issue comment <n> --body "..."
gh issue close <n>

# Make <child> a sub-issue of <parent>
gh api --method POST 'repos/{owner}/{repo}/issues/<parent>/sub_issues' \
  -F sub_issue_id=$(gh api 'repos/{owner}/{repo}/issues/<child>' --jq .id)

# List sub-issues, in map order
gh api --paginate 'repos/{owner}/{repo}/issues/<parent>/sub_issues' \
  --jq '.[] | {number, title, state, assignees: [.assignees[].login], labels: [.labels[].name]}'

# Mark <child> as blocked by <blocker>
gh api --method POST 'repos/{owner}/{repo}/issues/<child>/dependencies/blocked_by' \
  -F issue_id=$(gh api 'repos/{owner}/{repo}/issues/<blocker>' --jq .id)

# List open blockers (empty means startable)
gh api --paginate 'repos/{owner}/{repo}/issues/<n>/dependencies/blocked_by' \
  --jq '.[] | select(.state == "open") | .number'
```

"Publish to the issue tracker" means create a GitHub issue. "Fetch the ticket" means read it as above.

## Wayfinding operations

Used by `wayfinder`. The map is an issue with sub-issues as tickets.

- **Map**: an issue labelled `wayfinder:map`.
- **Child ticket**: a sub-issue of the map, labelled `wayfinder:research`, `wayfinder:grilling` or `wayfinder:task`.
- **Blocking**: the blocking command above. A ticket is unblocked when every blocker is closed.
- **Frontier**: list the map's sub-issues; keep those that are open, have no assignee and have no open blockers. The first in map order wins.
- **Claim**: `gh issue edit <n> --add-assignee @me`, as the session's first write.
- **Resolve**: comment the answer, close the issue, then append a gist and link to the map's Decisions-so-far.
