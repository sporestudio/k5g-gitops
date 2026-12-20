# AGENTS.md

Instructions for AI coding agents (Claude Code, Cursor, and similar) working on
this repository. `CLAUDE.md` imports this file. Claude Code also loads the
path-scoped rules in [`.claude/rules/`](.claude/rules/); when they disagree
with this file, this file wins and the rule must be fixed.

**Language:** everything committed is written in English. The author may talk
to you in Spanish: reply in the language you are addressed in.

## Project

`k5g-gitops` declares what [Flux](https://fluxcd.io/flux/) deploys in the
clusters of [k5g](https://github.com/sporestudio/k5g), a personal Kubernetes
lab for telco workloads (IMS, later 5G) and a public portfolio. Everything else
lives in k5g:

- the Ansible that builds the cluster, including the role `flux` that installs
  Flux once;
- the Helm charts, container images and tools;
- the design, in [`docs/ims/design.md`](https://github.com/sporestudio/k5g/blob/dev/docs/ims/design.md);
- the issues: epics and stories.

Read that design before adding components. k5g's `AGENTS.md` holds the general
conventions (way of working, Git workflow); this file holds what is specific
to this repository. Locally the two repositories are cloned side by side
(`../k5g`).

**Current status:** Phase 2 (IMS on Kubernetes). Flux syncs `clusters/lab/`:
local-path-provisioner, External Secrets and mariadb-operator in
`infrastructure/controllers/`, OpenBao in `infrastructure/configs/`, and
ims-dns, MariaDB and PyHSS in `apps/`. The other components arrive with the next stories of the
[Phase 2 plan](https://github.com/sporestudio/k5g/blob/dev/docs/ims/design.md#implementation-plan).

## How Flux runs here

1. `clusters/lab/flux-system/` was generated with the flux CLI and committed:
   - `gotk-components.yaml`: the namespace, CRDs and controllers;
   - `gotk-sync.yaml`: a GitRepository on `main` of this repository, and a
     Kustomization of `./clusters/lab`.
2. The k5g role `flux` applies those two files once, while it provisions the
   VM. It does not use `flux bootstrap`: the repository is public, Flux only
   reads it, and so it needs no token or deploy key.
3. From then on Flux manages itself:
   - source-controller fetches `main` every minute;
   - kustomize-controller builds `clusters/lab/` (`flux-system/` included)
     and applies it with server-side apply;
   - objects removed from Git are pruned.

   Merging to `main` is deploying.

Consequences:

- A manual change in the cluster is reverted at the next reconciliation. Do not
  `kubectl apply` by hand, except to debug or to repair a broken `flux-system`.
- Upgrading Flux is a PR that regenerates `gotk-components.yaml` (README.md §
  Upgrade Flux), not a re-run of Ansible.

## Repository map

```text
k5g-gitops/
├── AGENTS.md / CLAUDE.md
├── .claude/                 # Claude Code: settings, path-scoped rules
├── .github/workflows/       # ci.yml: pre-commit, manifests; conventions.yml: PR title, commits
├── clusters/lab/            # flux-system/ and the Flux Kustomizations of the lab
├── infrastructure/          # controllers/ and configs/, each with base/ and lab/
├── apps/                    # The IMS: base/ims/ and the lab/ overlay
├── scripts/validate.sh      # kustomize build + kubeconform, without a cluster
├── CONTRIBUTING.md          # What differs from the k5g guide
├── CODE_OF_CONDUCT.md       # Same text as in k5g: change both
├── SECURITY.md              # Reports go to the k5g form
├── LICENSE                  # MIT
└── README.md
```

## Firm rules

- **The repository is public. No secrets, ever,** not even lab ones: no
  `Secret` objects, no kubeconfigs, keys or tokens. Secrets live in OpenBao and
  reach pods through External Secrets; this repository only references them.
- **Never edit generated files** (`clusters/*/flux-system/gotk-*.yaml`).
  Regenerate them with the flux CLI.
- **Pin every version:** chart versions, image tags, Git tags or commits. No
  `latest`, no branches. There are two exceptions:
  - `flux-system`, which follows `main` of this repository;
  - stage 1 charts from k5g `dev`, with `reconcileStrategy: ChartVersion`.
- **Order with `dependsOn`,** not with retries or timing.
- `base/` stays cluster-agnostic; lab values go in `lab/` overlays.
- Telco exceptions (`hostNetwork`, `NET_ADMIN`, SCTP, fixed UDP ports) carry a
  comment explaining why.

Details and the how-to: [`.claude/rules/manifests.md`](.claude/rules/manifests.md).

## Checks

| Check | Local | CI |
| --- | --- | --- |
| Lint hooks: whitespace, `check-yaml`, `detect-private-key`, yamllint, markdownlint, shellcheck | `pre-commit run --all-files` | `pre-commit hooks` |
| Manifests: `kustomize build` + `kubeconform -strict` with the Kubernetes, Flux and ESO schemas | `scripts/validate.sh <schemas>` (README.md § Validate locally) | `Manifests` |
| Conventional Commits | commit-msg hook | `PR title and commit messages` |

pre-commit is a pipx tool here (no Poetry); the author may run it from k5g's
venv (`../k5g/.venv/bin/pre-commit`). **Never use `--no-verify`.** The
definition of done for a change is that Flux reconciles it on the lab VM:
`flux get all -A` shows every object `Ready`. Report the real result.

## Git workflow

- Only `main`. Short topic branches named `<type>/<issue>-<slug>`, where the
  issue is the k5g story (for example `feat/36-flux-system`). Open a PR into
  `main`.
- Every PR description says `Part of sporestudio/k5g#<n>`. Closing keywords
  do not work across repositories; the k5g PR closes the story.
- [Conventional Commits](https://www.conventionalcommits.org/) with types
  `feat`, `fix`, `chore`, `docs`, `refactor`, `test` and `ci`. The scope is the
  cluster when the change touches one: `feat(lab): Deploy PyHSS`. Write the
  description in English, starting with a capital letter, in the imperative.
  Keep the first line under 72 characters.
- **Never squash:** PRs are merged with merge commits. The author opens and
  merges them unless they say otherwise.
- **Before pushing,** check that the branch's PR is not already merged
  (`gh pr list --state all --head <branch>`). Never reuse a merged branch.
- Never push to `main` directly or force-push: `main` is what the cluster
  runs.
- Milestone tags (`v0.2.0`, ...) match k5g's, are annotated, and are never
  moved or deleted.

## Documentation

Keep `README.md` in sync: layout, how the cluster syncs, local validation, and
the Flux upgrade procedure. Design changes (components, versions, network) go
in k5g's `docs/ims/design.md`, in a k5g PR.
