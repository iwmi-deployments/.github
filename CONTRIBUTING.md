# Contributing

Thanks for helping with IWMI's web apps. Every repository in `iwmi-deployments` follows the [repository and data policy](POLICY.md).

- **Changes go through a pull request.** Never force-push or delete the default branch. Fill in the PR template's checklist.
- **Never commit** secrets, `.env` files, keys, personal data or Restricted data. CI runs `gitleaks` over the full history. If something slips in, stop and tell an owner: rotate the secret first, then clean the history.
- **Data:** a PR that adds or changes a dataset states its class, source, licence and the date it must be open by, in `docs/DATA-POLICY.md`.
- **Licences:** by contributing you agree that your contribution is released under the repository's licence: MIT or GNU for code, and CC BY 4.0 for docs and outputs.
- **Releases** go only through the app's public deployment controller, from an allow-listed tag, with environment approval. Don't deploy from your machine.
- **Workflows:** pin third-party Actions by full commit SHA, with the version in a comment.
- **Security problems:** report them privately, as [SECURITY.md](SECURITY.md) explains.
- **Conduct:** see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
