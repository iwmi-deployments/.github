# .github

These are the organisation-wide defaults for `iwmi-deployments`:
- `profile/README.md`: the organisation's public profile
- `POLICY.md`: the repository and data policy
- `SECURITY.md`: how to report security problems
- `pull_request_template.md`: the default PR template
- `rulesets/`: the default organisation rules. GitHub only accepts organisation rulesets on GitHub Team, so create them after an upgrade, with `gh api -X POST orgs/iwmi-deployments/rulesets --input <file>` for each file:
  - `repository-policy.json`: only owners can delete or transfer a repository, or change its visibility
  - `default-branch.json`: in every repository, the default branch can't be deleted or force-pushed, and changes go through a reviewed pull request; owners may bypass the review while they are the only member

The `assets/` folder holds the headers and footer, styled on the IWMI publication template. The IWMI logo in them is © IWMI and is not covered by the open licence.

The docs are licensed under CC BY 4.0, © International Water Management Institute (IWMI).
