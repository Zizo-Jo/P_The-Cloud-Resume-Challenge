# Cloud Resume · 2027-01-01

## Portfolio · 2027-01-01
English and Spanish copy now covers the Aizon deployment improvement and the UPF Kubernetes pilot. Inline JavaScript syntax checked locally. Verified both languages against the deployed page.

## Repository migration · 2027-01-01
The repository and local checkout use cloud-resume. Check the GitHub OIDC subject against bootstrap/github-oidc.tf before changing the name again. Verify both the homepage and /ops/ source links after deployment.

## Current state
The [frontend module](infra/modules/frontend/main.tf) defines bucket versioning and response headers. The [backend module](infra/modules/backend/main.tf) defines point-in-time recovery, tracing and API access logging. Live AWS settings have not been verified in this documentation pass.

## Next check
Review [.checkov.yaml](.checkov.yaml) against the current resources. For each exception, identify the control and residual risk before changing it. Use the [runbook](docs/runbook.md) and [game day record](docs/gameday/2026-10-21.md) for operational context.

## Verification
In an isolated Python 3.12 environment install `tests/requirements.txt` and run `python -m pytest`. For infrastructure edits run `terraform fmt -check -recursive infra` and review the [deployment triggers](.github/workflows/deploy.yml). Record local checks separately from any authorized deployment evidence.
