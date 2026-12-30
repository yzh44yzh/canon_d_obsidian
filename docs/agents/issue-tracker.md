# Issue tracker

Use GitHub Issues in yzh44yzh/canon_d_obsidian. Pass
`-R yzh44yzh/canon_d_obsidian` to gh issue commands. Check the target before writes.

## Wayfinding operations

- Read the [map](https://github.com/yzh44yzh/canon_d_obsidian/issues/1)
  and its Notes first. Use the local glossary and any relevant plugin ADRs.
- List children with `gh api --paginate repos/yzh44yzh/canon_d_obsidian/issues/1/sub_issues`.
  In map order, take the first open, unassigned child with zero open blockers
  in `issue_dependencies_summary.blocked_by`, unless the user names another.
  Completed research and the repository decision live in the original tracker.
- Claim an open ticket with `gh issue edit NUMBER --add-assignee @me` before work.
  Follow its Wayfinder type. Use names for all human-facing links.
- Record the answer in a comment, close the ticket and add a short named link
  under Decisions so far. Re-read the map before editing it.
- Create tickets with a Question section and one wayfinder label for grilling,
  prototype, research or task. Use native GitHub sub-issues and dependencies.
  POST to issues/1/sub_issues with sub_issue_id, then to
  issues/NUMBER/dependencies/blocked_by with issue_id. Both take numeric database IDs.
- Keep the map focused on planning. Move newly specific questions out of
  Not yet specified and into tickets. Keep implementation separate.
