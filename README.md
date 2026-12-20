# k5g-gitops

[![CI](https://github.com/sporestudio/k5g-gitops/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/sporestudio/k5g-gitops/actions/workflows/ci.yml)

What [Flux](https://fluxcd.io/flux/) deploys in the clusters of
[k5g](https://github.com/sporestudio/k5g), a Kubernetes lab for telco workloads.
k5g builds the cluster and holds the Helm charts and the design; this
repository only declares what runs in each cluster. Flux watches `main` and
applies it.

## Layout

```text
clusters/
└── lab/                           # The k5g lab VM (k8s-master)
    ├── flux-system/               # Flux itself: generated, never edited by hand
    │   ├── gotk-components.yaml   # Controllers and CRDs (flux install --export)
    │   ├── gotk-sync.yaml         # GitRepository + Kustomization of clusters/lab
    │   └── kustomization.yaml
    ├── infrastructure.yaml        # Flux Kustomizations of the platform layers
    ├── apps.yaml                  # Flux Kustomization of the IMS, with the lab's variables
    └── kustomization.yaml
apps/
├── base/ims/                      # The IMS, cluster-agnostic (${variables} for lab values)
│   ├── charts.yaml                # Source of our own charts: k5g, branch dev
│   ├── dns/                       # ims-dns: CoreDNS for the IMS domain
│   ├── mariadb/                   # The IMS's MariaDB, its databases, users and passwords
│   └── pyhss/                     # The HSS, from the chart in k5g, and the key of its API
└── lab/
infrastructure/
├── controllers/                   # Operators and their CRDs, applied first
│   ├── base/                      # One folder per component, cluster-agnostic
│   │   ├── external-secrets/      # Secrets from OpenBao, password generators
│   │   ├── local-path-provisioner/
│   │   └── mariadb-operator/      # MariaDB servers, databases, users and grants as CRs
│   └── lab/                       # The lab's selection and values
└── configs/                       # What needs those CRDs, applied second
    ├── base/
    │   └── openbao/               # OpenBao, its seal key, its ClusterSecretStore
    └── lab/
scripts/
└── validate.sh                    # Validation of every Kustomize overlay, without a cluster
```

More platform components and IMS network functions arrive with the next
stories. The target layout is in the
[Phase 2 design](https://github.com/sporestudio/k5g/blob/dev/docs/ims/design.md#layout-of-k5g-gitops).

## How the cluster syncs

The Ansible role `flux` in k5g applies `clusters/lab/flux-system/` once, while
it provisions the VM. From then on Flux manages itself from this repository:

1. The `flux-system` GitRepository pulls `main` every minute.
2. The `flux-system` Kustomization applies `clusters/lab/` (`flux-system/`
   included) as soon as the source changes, and at least every ten minutes. It
   prunes what was removed from Git.

The repository is public, so Flux reads it without credentials. A change made
by hand in the cluster is reverted at the next reconciliation: change it here.

## Rules

- **No secrets, ever,** not even lab ones. Secrets live in OpenBao and reach the
  pods through External Secrets; this repository only references them.
  How to declare one:
  [`.claude/rules/manifests.md`](.claude/rules/manifests.md#secrets).
- Only `main`. Work on short branches and open a PR into `main`. PRs are
  merged with merge commits, never squashed.
- Every PR references its story in k5g: `Part of sporestudio/k5g#<n>`.
- [Conventional Commits](https://www.conventionalcommits.org/) with the
  cluster as scope: `feat(lab): Deploy PyHSS`.
- Pin every chart and image to an exact version. No `latest`.

## Validate locally

Install the Git hooks once, with [pre-commit](https://pre-commit.com/) as a
pipx tool:

```sh
pipx install pre-commit
pre-commit install
```

Validate the manifests the way CI does: `kustomize` and `kubeconform` in
`PATH` (versions pinned in [`ci.yml`](.github/workflows/ci.yml)), and the Flux
CRD schemas of the pinned release extracted to a folder:

```sh
mkdir -p /tmp/flux-crd-schemas
curl -fsSL https://github.com/fluxcd/flux2/releases/download/v2.10.2/crd-schemas.tar.gz \
  | tar -xz -C /tmp/flux-crd-schemas
scripts/validate.sh /tmp/flux-crd-schemas
```

## Upgrade Flux

1. Read the [release notes](https://github.com/fluxcd/flux2/releases) of every
   version between the current one and the target.
2. With the flux CLI of the target version, regenerate the components:

   ```sh
   flux install --export > clusters/lab/flux-system/gotk-components.yaml
   ```

3. Update `FLUX_VERSION` and `FLUX_SCHEMAS_SHA256` in
   [`ci.yml`](.github/workflows/ci.yml), and `flux_version` in the k5g role
   `flux`.
4. Open a PR. Once it is merged, Flux upgrades itself.

## Contributing

See [Contributing](CONTRIBUTING.md) and the
[Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities in private, as
the [security policy](SECURITY.md) explains.

## License

[MIT](LICENSE)
