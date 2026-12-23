# Git Bolt

This repository uses [git-bolt 6.1.0](https://github.com/servil-software-factory/git-bolt/releases/tag/v6.1.0%2Bb3-3enznhvxfgcv3zge9jq2406sm8p9wrs0bkar4pyzad6hxxywatzh) to check the integrity of its Git history.

## Verification

The [Git Bolt integrity workflow](../.github/workflows/git-bolt-verify.yml) runs on pushes to `main`, pull requests, manual runs and a daily schedule at 12:43 UTC. It checks out all history and tags with read-only access, checks the release binary against its pinned SHA-256 digest and runs `git bolt verify --no-shallow`.

Git Bolt compares repository objects with earlier observations in its Notebook and checks existing anchors and stamps. Only successful runs on `main` can save the Notebook. Pull requests can read the baseline. Version 6 stores its per-repository Notebook in `.git/bolt-notebook`. The workflow restores the v5 cache separately and compares it using `git bolt migrate --from` before full verification; the old Notebook is only read. The v6 Notebook is saved under a separate cache key on successful default-branch runs. If neither baseline is available, the workflow fails rather than silently resetting integrity history. A damaged Notebook must be investigated before a replacement can be saved. Preserve evidence of any mismatch and investigate before making changes.

## Optional merge stamping

A collaborator with write, maintain or admin access can comment `/bolt-merge` or `/bolt-merge squash` on an open, non-draft pull request that meets GitHub's merge requirements. The [pinned merge workflow](https://github.com/servil-software-factory/.github/blob/98c884b780a6db84cd4a331086bf03096457db3d/.github/workflows/bolt-merge.yml) verifies the caller and pull request, stamps the merge or squash commit and verifies the result. Ordinary merges and direct pushes remain unstamped by this workflow.

## Updates

A separate scheduled task checks [stable releases](https://github.com/servil-software-factory/git-bolt/releases) daily around 8 AM Eastern. It updates the release URL and checksum in the verification workflow, the upstream commit in [bolt-merge.yml](../.github/workflows/bolt-merge.yml) and this document. Automatic merges require compatible versions, passing checks and compliance with repository rules.

**Version 6 compatibility:** Upgrade developer installations before creating or pushing v6 digest-bound tags; v5 hooks reject those tags. Existing v1–v5 tags remain verifiable. The migration also verifies older stamps and preserves the legacy Notebook for investigation.
