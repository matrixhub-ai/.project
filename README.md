# MatrixHub `.project`

`.project` (dot-project) is a CNCF initiative to centralize and automate metadata management for all CNCF projects.
This repository holds the canonical metadata for [MatrixHub](https://matrixhub.ai) and is maintained by MatrixHub maintainers.

## What's in this repo

| File | Purpose |
|------|---------|
| `project.yaml` | Canonical project metadata (name, maturity, repositories, governance links, …) |
| `maintainers.yaml` | Maintainer and reviewer roster used for drift detection and mailing-list sync |
| `CODEOWNERS` | Designates a maintainer to review metadata changes |
| `.github/workflows/validate.yaml` | CI — validates `project.yaml` and `maintainers.yaml` on every PR |
| `.github/workflows/update-landscape.yml` | Automatically proposes landscape updates when `project.yaml` changes |
| `.github/workflows/check-links.yml` | Every other week, checks that all links and maintainer handles still resolve and opens an issue if not |

## Maintainer records

`maintainers.yaml` lists GitHub handles and teams only; it does not store names, email addresses, or company affiliations. Keep each maintainer's name, primary email, and current affiliation accurate in their LFID profile at [openprofile.dev](https://openprofile.dev), and keep current affiliations visible in this project's public maintainer or governance documentation. Updating one record does not update the others.

## Keeping metadata up to date

Open a pull request against this repository to update any metadata field.
The validate workflow will check schema correctness and block merge if validation fails.

The initial metadata was bootstrapped from public CNCF and GitHub sources, then checked against the MatrixHub Sandbox application and [public maintainer list](https://github.com/matrixhub-ai/matrixhub/blob/main/MAINTAINERS.md). Maintainers should keep both records current.

The landscape update workflow requires a `LANDSCAPE_REPO_TOKEN` repository secret with access to propose changes in `cncf/landscape`. It skips the update until that secret is configured.

## Resources

- [`.project` documentation](https://github.com/cncf/automation/tree/main/utilities/dot-project)
- [Schema reference](https://github.com/cncf/automation/blob/main/utilities/dot-project/SCHEMA.md)
- [CNCF Automation repository](https://github.com/cncf/automation)
