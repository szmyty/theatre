# Contributing to Theatre

Theatre is a Jellyfin, Caddy and gocryptfs deployment with Bash provisioning,
Docker Compose and Google Cloud workflows. Start with [README.md](README.md)
and the relevant guide under [docs/](docs/).

## Development setup

Clone the repository and branch from the current default branch, `master`:

```bash
git clone https://github.com/szmyty/theatre.git
cd theatre
git switch -c docs/describe-your-change
```

Git and Bash are sufficient for documentation edits and the syntax checks below.
Docker with the Compose plugin is needed to validate Compose configuration or
run containers. Google Cloud credentials and a deployed VM are not required for
ordinary contribution checks.

Keep environment values, service-account keys, DuckDNS tokens, gocryptfs keys,
Jellyfin configuration and media outside source control. Use synthetic values
when sharing examples or reproduction steps. The ignored paths in
[.gitignore](.gitignore) are a baseline, not a guarantee that a staged file is safe
to publish.

## Development standards

- Put deployment behavior in the focused scripts under
  `infrastructure/scripts/`; keep workflows as orchestration. Read
  [DEPLOY-SCRIPTS.md](docs/DEPLOY-SCRIPTS.md) before changing provisioning.
- Match the surrounding format: two spaces for YAML and four for Bash. Quote
  shell expansions and use the existing logging and configuration conventions.
- Preserve repeatable setup and recovery. For changes that modify disks,
  encryption, Docker data or backups, describe preconditions, failure behavior
  and how an operator recovers.
- Update the relevant setup or operations guide when commands, defaults,
  environment variables or paths change. Do not mix unrelated formatting or
  dependency updates into a focused change.

## Checks before a pull request

From the repository root, check the diff and parse every tracked shell script:

```bash
git diff --check
git ls-files -z '*.sh' | xargs -0 -n 1 bash -n
```

`bash -n` checks syntax without executing provisioning. It does not prove that a
script is safe or works on a VM. The repository currently has no declared unit
test runner or pull-request test workflow; include focused synthetic tests or a
clear reproduction for behavior changes, and report exactly what you ran.

For Compose edits, use `docker compose config --quiet` in a disposable checkout
with synthetic configuration and a placeholder `config/secrets/duckdns_token.txt`.
This validates configuration without starting containers. Do not attach real
media or credentials to a development test. Building Caddy downloads dependencies;
starting this stack binds host ports and paths, so runtime testing needs an
explicitly isolated environment.

Do not run `infrastructure/bootstrap.sh`, the provisioning/restore/upload scripts
or the deployment, backup and VM-schedule workflows as routine tests. These can
format disks, change services, copy data or mutate cloud resources. Any authorized
runtime test should use disposable resources and record its cleanup and recovery
checks separately from local syntax validation.

## Pull-request workflow

1. Choose a bounded issue or describe the problem and intended behavior.
2. Make one focused change on your branch and inspect `git diff` plus the staged
   file list, especially for configuration and generated output.
3. Open a pull request targeting `master`; use a draft while work or review is
   pending.
4. Explain the change, link the issue and list checks, results and anything not
   exercised. Include synthetic reproduction steps where useful.
5. Wait for maintainer review before merging or running deployment workflows.

For vulnerabilities, follow [SECURITY.md](SECURITY.md) rather than opening a
public issue with sensitive details.
