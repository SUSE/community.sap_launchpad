# Developer notes

Notes for the maintainers of this automation. The [README](./README.md) explains why this branch has no collection code.

## Files

| File | Purpose |
| :--- | :--- |
| `.github/workflows/downstream_sync.yml` | Finds the next upstream tag, transforms it, runs the checks and publishes the branch and the tag |
| `scripts/transform.py` | Applies the changes from the config. It is the same for every collection and has no collection-specific content |
| `scripts/transform_config.yml` | Defines the downstream changes for this collection |
| `README.md` | Explains to visitors why this branch has no code and where the code is |
| `DEV_NOTES.md` | This file |

## How it works

The workflow `Sync Upstream and Transform Downstream` runs every day at 06:00 UTC and can be started manually. A
scheduled run is never a dry run, so it publishes when the checks pass.

The schedule is only the time at which the run is queued. GitHub starts it when a runner is available, so under load it
can start later than 06:00 UTC.

1. Clone upstream and find the oldest upstream tag that is not older than the minimum tag (`MIN_TAG` in the workflow)
   and has no `<version>-suse` tag in this repository yet.
2. Check out that tag into the branch `suse-<version>`.
3. Apply the changes from `scripts/transform_config.yml` with `scripts/transform.py`, commit them and create the
   annotated tag `<version>-suse`. When a change cannot be applied, the job fails and nothing is published.
4. Pass the branch and the tag to the next jobs as a git bundle artifact. The artifact is kept for one day.
5. Run `ansible-lint` and `ansible-test sanity` against the transformed branch from the bundle.
6. Only when all checks pass, push the branch and the tag to this repository.

Only one tag is handled per run, so every release is checked on its own. A backlog of new upstream tags is worked off
one tag per day.

### Manual run

Start the workflow in the **Actions** tab with **Run workflow**. The input `dry_run` is `true` by default. A dry run
transforms and checks the next tag but pushes nothing. Set it to `false` to publish.

## Comparing a release with upstream

Every `suse-<version>` branch starts from the upstream tag `<version>`. The first commit on top of it is the automated
transformation. Later commits are downstream hotfixes. To see everything that differs from upstream, compare the branch
with the upstream tag:

```console
git remote add upstream <UPSTREAM_URL from the workflow>
git fetch upstream tag 1.3.0
git diff 1.3.0 suse-1.3.0
```

To list the commits on top of the upstream tag, with the transformation at the bottom:

```console
git log --oneline 1.3.0..suse-1.3.0
```

## Transformation

All downstream changes are defined in [scripts/transform_config.yml](./scripts/transform_config.yml). The
script [scripts/transform.py](./scripts/transform.py) applies them and stops with an error when a change cannot be
applied, so a broken transformation is never published.

To try it locally against a checkout of the upstream collection:

```console
python3 -m pip install ruamel.yaml
python3 scripts/transform.py --build_dir /path/to/upstream/checkout --config scripts/transform_config.yml
```

Run it only on a throw-away checkout, because it modifies and removes files.

## Package build

The openSUSE package is built from this repository with the Open Build Service. The source revision can be a tag
`<version>-suse`, or the branch `suse-<version>` to include downstream hotfixes. The package replaces the installed
files, so a hotfix keeps the version from `galaxy.yml` and only the package release changes.

## Maintenance

### Routine maintenance

None. Once the setup is done, new upstream tags are picked up automatically, one per day.

### When upstream changes its checks

The checks in the workflow must stay equal to, or stricter than, what upstream runs, so that a release is never published
that upstream itself would reject. When upstream changes any of the following, change the same in the workflow:

- The `ansible-core` versions that upstream runs `ansible-test sanity` with: the `matrix.ansible` list in the
  `sanity-supported` job.
- The `ansible-lint` version or its configuration: the `ansible/ansible-lint` version in the `ansible-lint` job.
- The Python version needed by upstream tooling, if it ever matters for the checks.

The upstream CI workflows are the source of truth for these values.

### When upstream changes its content

The changes in `scripts/transform_config.yml` match files, lines and text of the upstream collection. When upstream
renames or removes something that a change refers to, that change stops having an effect, and for text replacements it
does so without any error. After a larger upstream change, run the workflow manually with `dry_run` set to `true` and
read the log of the transformation step.

### When a tag does not pass the checks

The workflow always works on the oldest tag that has no downstream release. If that tag fails `ansible-lint` or
`ansible-test sanity`, nothing newer is processed until it passes. Raise `MIN_TAG` in the workflow above the failing tag
to skip it.

### Versions of the workflow tooling

Update the versions of the actions in the workflow (`actions/checkout`, `actions/setup-python`,
`actions/upload-artifact`, `actions/download-artifact`, `ansible-community/ansible-test-gh-action`) when they are
retired. `ruamel.yaml` is installed without a version, so a new release of it is used automatically. If a new release
changes the formatting of the transformed YAML files, pin the version in the `Install transformation requirements`
step.

## Use for another collection

The workflow and `scripts/transform.py` do not depend on the collection. To use them for another one, copy the
workflow, the `scripts/` directory, `LICENSE`, `README.md` and this file into the new repository, and then change:

- the `env` block of the workflow: `UPSTREAM_URL` and `MIN_TAG`, and `TAG_SUFFIX` and `BRANCH_PREFIX` if needed,
- the changes in `scripts/transform_config.yml`,
- the collection name and links in the title, the introduction and the first row of the table in the README.
