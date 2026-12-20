# Security policy

This repository follows the
[security policy of k5g](https://github.com/sporestudio/k5g/blob/dev/SECURITY.md):
what it covers, the supported versions, and the weaknesses accepted in a
disposable lab. The manifests here are for that lab. **They are not meant for
production.**

## Report a vulnerability

Do not open a public issue. Report it in private with the form of k5g, which
receives the reports of both repositories:
[Report a vulnerability](https://github.com/sporestudio/k5g/security/advisories/new).

## What to report about this repository

- A secret in a file or in the Git history. Secrets belong in OpenBao, and
  this repository only references them.
- A manifest that gives a workload or a user more access than it needs.
- A way for a pull request to abuse the CI, or to reach the cluster without
  being merged into `main`.

Only `main` gets fixes: it is what the cluster runs.
