# GitHub Actions permissions

All four workflows declare the same workflow-level GitHub token permission:

```yaml
permissions:
  contents: read
```

No job overrides that declaration. This gives the workflow's `GITHUB_TOKEN`
read access to repository contents, including checkout where used. The workflows
do not push commits or tags, publish GitHub releases or packages, write issues or
pull requests, or create GitHub deployments, so those write scopes are not
requested. With an explicit permissions map, unspecified token permissions are
set to `none`; organization or repository restrictions may further limit access.

This is least privilege for the **GitHub token**, not a claim that workflow
execution is read-only. The workflows authenticate to Google Cloud separately
and can change infrastructure or data.

## Current workflow inventory

| Workflow                                                        | Declared triggers                        | GitHub access                                                                   | Separate operational authority                                                               |
| --------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [Deploy VM](../.github/workflows/deploy.yml)                    | Manual `workflow_dispatch`               | `contents: read`; checks out source                                             | Creates or updates VM metadata and can reset/start a VM.                                     |
| [Deploy Full Stack](../.github/workflows/deploy_full_stack.yml) | Manual `workflow_dispatch`               | `contents: read`; checks out source                                             | Creates/attaches disks, provisions a VM, copies secrets and runs privileged setup scripts.   |
| [Backup](../.github/workflows/backup.yml)                       | Daily schedule and manual dispatch       | `contents: read`; the config-backup job checks out source                       | Runs backup over SSH and can create disk snapshots; uses the configured storage destination. |
| [VM Schedule](../.github/workflows/vm-schedule.yml)             | Start/stop schedules and manual dispatch | `contents: read` is the common ceiling; this workflow does not check out source | Reads VM status and can start/stop the VM.                                                   |

These are the declared source behaviors, not evidence that credentials,
schedules, branch protections or deployed resources are configured or working.
The repository currently declares no `push` or `pull_request` workflow trigger.
A contribution is not permission to dispatch these operational workflows.

## Google Cloud authentication is a separate boundary

Each operational job uses `google-github-actions/auth` with
`credentials_json: ${{ secrets.GCP_SA_KEY }}`. The current implementation uses a
service-account key supplied as a GitHub secret. It does **not** use GitHub OIDC
or Workload Identity Federation, so it does not request `id-token: write`.

Google Cloud IAM grants the service account its cloud permissions; changing
`contents: read` cannot restrict those permissions. Repository secrets and
variables also supply target coordinates and application configuration. Never
copy credential values into source, workflow output, issues or pull requests.
The available key, its IAM roles and effective live access have not been audited
by this document.

If authentication is migrated to Workload Identity Federation, review the
provider's trust conditions, allowed repository/ref, service-account IAM and any
required job-level `id-token: write` together. Changing the token map alone is
not that migration.

## Reviewing a future permission change

Keep the workflow-wide token ceiling read-only unless an actual GitHub operation
requires more. A change should identify the specific API/action and scope it
needs, give that scope only to the relevant job, and explain how it is tested.
Review triggering events, checked-out code, credential exposure and cloud IAM
independently. A new release, package, deployment or repository-write capability
needs its own review; it is not implied by a cloud deployment already existing.

For the GitHub permission rules, see the
[workflow syntax reference](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#permissions).
