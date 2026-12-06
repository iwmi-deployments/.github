<img src="https://raw.githubusercontent.com/iwmi-deployments/.github/main/assets/banner-policy.png" alt="Repository and data policy. Draft v0.1 for approval by the IWMI Research Group Lead" width="100%">

> **Draft v0.1.** For approval by the IWMI Research Group Lead. It applies to every repository in `iwmi-deployments`.

The policy applies three IWMI and CGIAR policies to the code and data kept here:
- the [CGIAR Open and FAIR Data Assets Policy](https://cgspace.cgiar.org/server/api/core/bitstreams/3c39bf16-b35d-4faa-b509-b29d045a9144/content), effective 16 April 2021 (FAIR policy below)
- [IWMI's policy on intellectual property](https://www.iwmi.org/wp-content/uploads/2024/12/ip-policy_international-water-management-institute.pdf), which follows the CGIAR Principles on the Management of Intellectual Assets
- the [IWMI terms of use](https://www.iwmi.org/terms-of-use/)

Where this page and those policies differ, the policies win.

## 1. Licences

| What | Licence | Source |
|---|---|---|
| Source code, models, APIs | **MIT** (or GNU GPL/LGPL/AGPL), copyright IWMI | FAIR §4.1.b.i |
| App outputs: charts, tables, scenario results, reports | **CC BY 4.0** (or CC0) | FAIR §4.1.b.i; IWMI publications |
| Third-party data and services | The source's own licence, recorded in the app's `docs/DATA-POLICY.md` | — |
| Docs in this repository | CC BY 4.0 | — |

- **What every app repo carries:** a `LICENSE` file, a matching `license` field in `package.json` (or the equivalent), and a licence statement in its Terms of use.
- **Exceptions:** a closed licence is allowed only under a Restricted Use Agreement, a Limited Exclusivity Agreement or another contractual confidentiality obligation (FAIR §4.1.b.ii), confirmed in writing by the Research Group Lead. Record the agreement's reference in the repo. Even then, the asset's metadata is still published.
- **Release check:** every release's `preflight.sh` checks the licence. It fails unless the code is MIT or GNU, or `LICENSE_EXCEPTION` names the agreement.

## 2. Visibility and open deposit

- **In development:** source repositories stay **private**. This is allowed. FAIR Annex 2 (vi) asks for internally developed source code to be deposited "upon completion of the software development". Never switch to a proprietary licence because a repo is private.
- **At the first public release:**
  1. Export the release tag with no git history.
  2. Scan the export with `gitleaks`.
  3. Leave out any non-redistributable data.
  4. Publish it under its licence as a **fresh** public repository here, or as a Zenodo or CGSpace deposit.
  5. Link the archive from the README and the Terms of use.
- **Never make a private repository public** if its history ever held private material.
- **Deployment controllers** are public and contain no app source.

## 3. Data in repositories

Data follows four classes:

| Class | Examples | Allowed in git? |
|---|---|---|
| **Open** | Public, redistributable datasets with a known licence | Yes. Record the licence and attribution in `docs/DATA-POLICY.md`. Keep each file under 50 MB; put larger data in CGSpace, Zenodo or object storage and link it. |
| **Restricted** | Partner data under a restricted-use agreement, embargoed or unpublished data | **No.** Server-side storage only, never in `public/`, the client bundle or git. Publish metadata only. |
| **Personal** | Anything that identifies a person: accounts, contact details, uploader identity | **No.** Server-side only, encrypted, with minimal access. |
| **Secret** | Tokens, keys, passwords, `.env` files | **Never.** Use GitHub environment secrets, Vercel environment variables or the local secrets folder. |

- **Pull requests:** a PR that adds or changes a dataset states its class, source, licence and attribution.
- **Release timing for publications:** data behind an IWMI publication follows the FAIR Annex 2 timelines. Data is made open within 12 months of collection, or within 6 months of the publication it supports, whichever is sooner, unless an agreement restricts it.

## 4. Security and access

- **Sign-in:** two-factor authentication is required for every member. Default member access is least privilege; grant per-repository access as needed.
- **Production releases:**
  - They go only through the app's public controller.
  - The release tag must be on an allow-list.
  - The run needs approval in a protected GitHub environment.
  - Deploy keys are read-only and scoped to one repository.
- **Automated checks:** every repository runs secret scanning (`gitleaks` in CI, plus GitHub secret scanning where available) and Dependabot.
- **Reporting problems:** see [SECURITY.md](SECURITY.md).

## 5. Attribution

For reuse of app outputs, credit:

> *"<App name>, International Water Management Institute (IWMI)"*

Credit dataset providers as each app's `docs/DATA-POLICY.md` lists them. The IWMI and CGIAR names and logos are not covered by the open licences.

## 6. Ownership and contact

- **Owner:** the IWMI Research Group Lead for each app approves licence exceptions, data classifications and the Terms of use.
- **Contact:** [iwmi@cgiar.org](mailto:iwmi@cgiar.org).

---

<img src="https://raw.githubusercontent.com/iwmi-deployments/.github/main/assets/footer.png" alt="International Water Management Institute (IWMI)" width="100%">
