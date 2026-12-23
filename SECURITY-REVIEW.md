# Security review: workflows and supply chain

This repository publishes `@gcoredev/proxy-wasm-sdk-as` to npm with semantic-release. A
defect in `.github/**` can publish a package nobody reviewed.

Check every change to `.github/**` or the lock file against the classes below.
`workflow-lint.yaml` checks the classes marked *(linted)* on every change to `.github/**`;
the rest need a reader.

- **C1 PR code on trusted runners or near secrets** *(linted)*. This repository is
  public: no job runs on a self-hosted runner. `pull_request_target` or `workflow_run`
  that checks out PR code while secrets are available is a finding.
- **C2 Secrets handed to movable code** *(linted)*. Every action outside this repository
  is pinned to a full commit SHA (Dependabot keeps the pins current), above all one that
  receives a write token.
- **C3 Floating tools where secrets or publishing are** *(partly linted)*. The release job
  installs only exact versions: Node and pnpm are pinned in `.github/setup-node`,
  semantic-release runs from the lock file, no `curl | sh`, no `dlx` or `@latest`. The lock
  file is committed and installs are frozen (`pnpm --frozen-lockfile`).
- **C4 Untrusted text in scripts** *(linted)*. PR titles, bodies, branch names, workflow
  inputs and step outputs are never interpolated into a `run:` script with `${{ }}`; pass
  them through `env:`.
- **C5 Poisoned caches** *(partly linted)*. No workflow restores a cache, so the release
  job cannot pick up one a pull-request job wrote.
- **C6 Secrets in the repository.** No credential in committed files or history. npm
  publishing uses trusted publishing (OIDC) and semantic-release uses the job's own
  `GITHUB_TOKEN`, so the repository holds no secret; one no workflow reads is deleted.
- **C7 Over-broad tokens** *(partly linted)*. `permissions:` are the least each workflow
  or job needs, with read-only as the default; checkouts set `persist-credentials: false`.
  No workflow uses Vault: secrets come from GitHub environments.
- **C8 Runner and repository settings** *(not lintable)*. Self-hosted runner groups must
  not accept public repositories. Checked in the organisation settings, not in this tree.

Releases run only from the release branches listed in `deploy.yaml`, each of which needs
a branch rule.
