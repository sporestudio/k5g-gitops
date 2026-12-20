# Contributing to k5g-gitops

Thank you for your interest. This repository declares what runs in the
clusters of [k5g](https://github.com/sporestudio/k5g), a personal learning
project. The
[k5g contributing guide](https://github.com/sporestudio/k5g/blob/dev/CONTRIBUTING.md)
applies here too: what helps, how to report a bug, and what a pull request
needs. This page only adds what is different.

Everyone who takes part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
Report a vulnerability in private, never in an issue: see the
[security policy](SECURITY.md).

## Where to open an issue

- **Here:** a manifest is wrong, Flux does not apply something, or a component
  deployed from this repository fails.
- **In [k5g](https://github.com/sporestudio/k5g/issues):** the VM, the Ansible
  roles, the container images, the charts or the design.

If you are not sure, open it in k5g.

## Propose a change

1. Fork the repository and install the Git hooks and the validation tools
   ([README: Validate locally](README.md#validate-locally)).
2. Start a short branch from `main`. There is no `dev` here: each cluster is a
   folder, not a branch.
3. Make the change, following [`AGENTS.md`](AGENTS.md) and the
   [manifest rules](.claude/rules/manifests.md). They are written for AI
   agents, and they are the conventions for everyone.
4. Check it:

   ```sh
   pre-commit run --all-files
   scripts/validate.sh <flux-schemas>
   ```

5. Open a pull request into `main`. The commits and the title use the cluster
   as scope when they touch one: `feat(lab): Deploy PyHSS`.

**Merging is deploying.** Flux applies `main` to the lab within a minute or
so. Say in the PR how you tested the change: on your own k5g cluster, or only
with the checks above.

Two rules have no exceptions: no secrets, not even lab ones, and no chart or
image without an exact version.

## License

Contributions are released under the [MIT license](LICENSE) of the repository.
