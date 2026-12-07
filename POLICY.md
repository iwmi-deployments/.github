<img src="https://raw.githubusercontent.com/iwmi-deployments/.github/main/assets/banner-policy.png" alt="Repository and data policy. Draft v0.1 for approval by the IWMI Research Group Lead" width="100%">

> **Draft v0.2.** For approval by the IWMI Research Group Lead. It applies to every repository in `iwmi-deployments`.

The policy applies three IWMI and CGIAR policies to the code and data kept here:
- the [CGIAR Open and FAIR Data Assets Policy](https://cgspace.cgiar.org/server/api/core/bitstreams/3c39bf16-b35d-4faa-b509-b29d045a9144/content), effective 16 April 2021 (FAIR policy below)
- [IWMI's policy on intellectual property](https://www.iwmi.org/wp-content/uploads/2024/12/ip-policy_international-water-management-institute.pdf), which follows the CGIAR Principles on the Management of Intellectual Assets
- the [IWMI terms of use](https://www.iwmi.org/terms-of-use/)

Where this page and those policies differ, the policies win. The full rule register, with sources, quotes and the checker that enforces it, is the `iwmi-cgiar-compliance` skill (`references/rules.md`). Where this page and the register differ, the register wins (ORG-05).

Each rule says where it comes from:
- **[CGIAR]** marks the FAIR policy's own text.
- **[IWMI practice]** marks a rule this organisation adds. It is not in the FAIR policy, but it is kept because it is sensible. Never cite an [IWMI practice] rule as CGIAR policy.

## 1. Licences

| What | Licence | Source |
|---|---|---|
| Source code, models, APIs, algorithms, databases | **MIT** (or GNU GPL/LGPL/AGPL), copyright IWMI | [CGIAR] FAIR §4.1.b.i: "MIT or GNU licenses shall be applied for software, algorithms, databases etc." |
| Data assets | Open Access under a permissive Creative Commons or similar licence, "e.g. CC 0 or CC BY", recorded in the metadata | [CGIAR] FAIR §4.1.b.i |
| App outputs: charts, tables, scenario results, reports | **CC BY 4.0** | [IWMI practice]: matches IWMI publications. FAIR names no version and also allows CC0 |
| Third-party data and services | The source's own licence, recorded in the app's `docs/DATA-POLICY.md` | [IWMI practice]. FAIR only mentions "third-party rights" (Annex 2 vi) |
| Docs in this repository | CC BY 4.0 (see [LICENSE](LICENSE)) | [IWMI practice] |

- **What every app repo carries:** a `LICENSE` file, a matching `license` field in `package.json` (or the equivalent), and a licence statement in its Terms of use.
- **Exceptions [CGIAR §4.1.b.ii]:** a closed licence is allowed only under a Restricted Use Agreement, a Limited Exclusivity Agreement or another contractual confidentiality obligation. Even then, the asset's metadata is published in a CGIAR repository. Record the agreement's reference in the repo.
- **Sign-off [IWMI practice]:** the Research Group Lead confirms each exception in writing. FAIR names no approver.
- **Release check:** every release's `preflight.sh` checks the licence. It fails unless the code is MIT or GNU, or `LICENSE_EXCEPTION` names the agreement.

## 2. Visibility and open deposit

- **In development [CGIAR Annex 2 vi]:** source repositories stay **private**. This is allowed. FAIR Annex 2 (vi) asks for internally developed source code to be deposited "upon completion of the software development". Never switch to a proprietary licence because a repo is private.
- **Loosened rules before the public launch [IWMI practice]:** until the first public release, the Research Group Lead may loosen a rule for an app, for example keeping the source private or holding data back while it is being validated. Each loosening:
  - is confirmed in writing by the Research Group Lead;
  - is recorded in the app's `docs/DATA-POLICY.md`, with its reason and its end (at the latest, the public launch);
  - never covers secrets, personal data or another party's restricted data, whose rules always apply.
- **Public preview (staging) [IWMI practice, STG-04]:** a staging site anyone with the link can open, before the public release. The source stays private, and every private-stage rule still applies. It also meets five conditions:
  1. A permanent banner on every page says it is a preview, not an official IWMI release, and that figures are illustrative.
  2. Search engines are kept out with `noindex` (a meta tag or an `X-Robots-Tag` header), on preview builds only. The checker blocks a preview without it.
  3. It holds test or illustrative data only: never personal or Restricted data.
  4. Legal pages may stay visible as drafts.
  5. The Research Group Lead confirms the preview once, in writing, recorded in the repo.
- **Metadata [CGIAR §4.1.a.iv, Annex 2 vii]:** publish metadata for every app and dataset in CGSpace, even when the asset itself is closed. For closed assets, do this within 6 months of the project's end at the latest.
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
- **Release timing [CGIAR Annex 2 iv]:** every dataset, not only data behind a publication, is made open within 12 months of the end of collection (or the relevant project milestone), or within 6 months of the publication it supports, whichever is sooner. The only exceptions are an agreement under §1 or an embargo extension the creator justifies (§4.1.b.vi). Record each dataset's date in `docs/DATA-POLICY.md`.
- **Personal data [CGIAR §4.2]:** handled under §4.1 of the CGIAR Research Ethics Code and IWMI's data protection policies. Each app that touches personal data has a privacy notice; start from [templates/privacy.md](templates/privacy.md).

## 4. Security and access

- **Sign-in:** two-factor authentication is required for every member. Default member access is `none` (least privilege); grant per-repository access as needed.
- **Owners [IWMI practice]:** at least two human owners, so the organisation never depends on one person. GitHub warns that a single-owner organisation "can become inaccessible". On a handover, the outgoing owner is removed only after the successor has proven their access with a release.
- **Public repositories:** only owners create public repositories, or make a repository public, and only after the checks in §2.
- **Production releases:**
  - They go only through the app's public controller.
  - The release tag must be on an allow-list.
  - The run needs approval in a protected GitHub environment.
  - Deploy keys are read-only and scoped to one repository.
- **Automated checks:** every repository runs:
  - secret scanning: `gitleaks` in CI, plus GitHub secret scanning and push protection where available;
  - Dependabot version and security updates;
  - Actions pinned by full commit SHA.
- **Reporting problems:** see [SECURITY.md](SECURITY.md).

## 5. Legal documents for each app

Every app has, before its public launch [IWMI practice]:
- `docs/legal/terms-of-use.md`: purpose, no warranty, acceptable use, licences, third-party data, liability, governing law (IWMI's clause, with privileges and immunities preserved). Start from [templates/terms-of-use.md](templates/terms-of-use.md).
- `docs/legal/privacy.md`: what is collected, browser storage, server logs, third parties, children, contact. Start from [templates/privacy.md](templates/privacy.md).
- `docs/DATA-POLICY.md`: data classes, inventory with licences and dates, loosened rules and their RG Lead approvals. Start from [templates/DATA-POLICY.md](templates/DATA-POLICY.md).

Before the public release, IWMI Legal signs off each legal document, and the sign-off is recorded in `.compliance/approvals.yml` with the file's sha256 [IWMI practice, ORG-02]. A public document carries no DRAFT marker or placeholder (ORG-03). Drafts may be shown on a public preview. The templates are not legal advice. Consult IWMI Legal before you add uploads, accounts or payments.

## 6. Attribution

For reuse of app outputs, credit:

> *"<App name>, International Water Management Institute (IWMI)"*

Credit dataset providers as each app's `docs/DATA-POLICY.md` lists them. The IWMI and CGIAR names and logos are not covered by the open licences.

## 7. Ownership and contact

- **Owner:** the IWMI Research Group Lead for each app approves licence exceptions, rules loosened before launch (including a public preview) and data classifications, recorded in `.compliance/exceptions.yml`. IWMI Legal signs off the legal documents in §5.
- **Contact:** [iwmi@cgiar.org](mailto:iwmi@cgiar.org).

---

<img src="https://raw.githubusercontent.com/iwmi-deployments/.github/main/assets/footer.png" alt="International Water Management Institute (IWMI)" width="100%">
