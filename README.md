# community.sap_launchpad - Downstream Automation

This branch contains **no collection code**. It holds only the automation that creates the downstream releases of the
[community.sap_launchpad](https://github.com/sap-linuxlab/community.sap_launchpad) Ansible Collection.

## Where the code is

| What | Where |
| :--- | :--- |
| Upstream collection (original code, issues, contributions) | [sap-linuxlab/community.sap_launchpad](https://github.com/sap-linuxlab/community.sap_launchpad) |
| Downstream collection (transformed code) | Branches `suse-<version>` in this repository, for example `suse-1.3.0` |
| Downstream releases | Tags `<version>-suse` in this repository, for example `1.3.0-suse` |
| Automation (this branch) | `.github/workflows/downstream_sync.yml` and `scripts/` |

To get the code, use one of the `suse-<version>` branches, or the upstream repository. Every `suse-<version>` branch
starts from the upstream tag `<version>`. The first commit on top of it applies the downstream transformation. Later
commits on the branch are downstream hotfixes, which are made without waiting for upstream.

Report problems with the collection itself in the upstream repository. Report problems with the downstream
transformation or the automation in this repository.

## Maintainers

How the branches are created, how to compare them with upstream and how to maintain this automation is described in
[DEV_NOTES.md](./DEV_NOTES.md).

## License

[Apache 2.0](./LICENSE)
