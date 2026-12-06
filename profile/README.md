<img src="https://raw.githubusercontent.com/iwmi-deployments/.github/main/assets/banner-profile.png" alt="IWMI Deployments: web apps for water research" width="100%">

This organisation is where [International Water Management Institute (IWMI)](https://www.iwmi.org) web apps are built and deployed. IWMI is a [CGIAR](https://www.cgiar.org) research centre.

Each app has two repositories:

| Repository | Visibility | Purpose |
|---|---|---|
| `<app>` | Private while the app is in development | Application source code, tests and docs. |
| `<app>-deploy` | Public | Deployment controller, with no app source. It promotes allow-listed release tags to Vercel through a protected, reviewed GitHub environment. |

## Apps

- **Basin Water Intelligence (BWI):** a WA+ water-accounting and scenario simulator for the Tana basin, Kenya. The source is in `bwi` (private, in development). Releases go through the [`iwmi-bwi-deploy`](https://github.com/iwmi-deployments/iwmi-bwi-deploy) controller.

## Policies

Every repository here follows the [Repository and data policy](https://github.com/iwmi-deployments/.github/blob/main/POLICY.md), which is based on:
- the [CGIAR Open and FAIR Data Assets Policy](https://cgspace.cgiar.org/server/api/core/bitstreams/3c39bf16-b35d-4faa-b509-b29d045a9144/content)
- [IWMI's policy on intellectual property](https://www.iwmi.org/wp-content/uploads/2024/12/ip-policy_international-water-management-institute.pdf)
- the [IWMI terms of use](https://www.iwmi.org/terms-of-use/)

The policy covers four rules:
- **Code** is MIT- or GNU-licensed.
- **App outputs** are CC BY 4.0.
- **Each dataset** keeps its own licence.
- **Source code** is published in an open archive at the first public release.

To report a security problem, see [SECURITY.md](https://github.com/iwmi-deployments/.github/blob/main/SECURITY.md). For anything else, email [iwmi@cgiar.org](mailto:iwmi@cgiar.org).

---

<img src="https://raw.githubusercontent.com/iwmi-deployments/.github/main/assets/footer.png" alt="International Water Management Institute (IWMI)" width="100%">
