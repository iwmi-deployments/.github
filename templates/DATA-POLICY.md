# <App name> data policy

> Template from `iwmi-deployments/.github` ([policy](../POLICY.md) §3 and §5). Signed off by IWMI Legal (`.compliance/approvals.yml`); exceptions confirmed by the Research Group Lead (`.compliance/exceptions.yml`).

This policy covers every dataset <App name> shows, computes, stores or receives. It applies the [CGIAR Open and FAIR Data Assets Policy](https://cgspace.cgiar.org/server/api/core/bitstreams/3c39bf16-b35d-4faa-b509-b29d045a9144/content) (2021):
- **[CGIAR §4.1.b.i]** Data is Open Access by default under a permissive Creative Commons or similar licence (e.g. CC0 or CC BY). Code is MIT or GNU.
- **[CGIAR §4.1.b.ii]** Data is closed only under a Restricted Use Agreement, a Limited Exclusivity Agreement or another confidentiality obligation, and its metadata is still published.
- **[CGIAR Annex 2 iv]** Datasets are open within 12 months of collection, or within 6 months of the publication they support, whichever is sooner.
- **[CGIAR §4.2]** Personal data is handled under the CGIAR Research Ethics Code.

The application code is MIT licensed (see [LICENSE](../LICENSE)). App outputs are CC BY 4.0 [IWMI practice].

## Classes

| Class | Meaning | Where it may live | Who can see it |
|---|---|---|---|
| **Open** | Licensed for reuse | `public/`, CDN, downloads | Anyone, with attribution |
| **Restricted** | Under an agreement, an embargo or partner confidentiality | Server-side only; never in `public/`, the client bundle or git | Signed-in users whose role grants it |
| **Personal** | Identifies a person | Server-side only, encrypted, with minimal access | The people who need it |
| **Secret** | Tokens, keys, passwords | Environment secrets only | Nobody reads them |

## Inventory

| Dataset | Source and owner | Licence | Class | Collected or published | Open by (Annex 2 iv) | CGSpace metadata | Where it lives |
|---|---|---|---|---|---|---|---|
| <name> | <provider> | <licence> | <class> | <date> | <date or agreement ref> | <handle or "due"> | <path> |

## Loosened rules before the public launch [IWMI practice]

| Rule loosened | Reason | Approved by RG Lead (date, reference) | Ends |
|---|---|---|---|
| Source repo kept private | In development (CGIAR Annex 2 vi) | <date> | First public release |

## Acceptable use, uploads and accounts

<Rules for API use, uploads (size, type, scanning, storage) and accounts, or "none yet".>

## Controls

| Control | Now | Planned |
|---|---|---|
| Access control | <…> | <…> |
| Rate limiting | <…> | <…> |
| Monitoring | <…> | <…> |

## Audit

<Date, who checked, findings, and any fake controls found (header, referer or user-agent checks) with their fix.>
