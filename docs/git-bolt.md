# Git Bolt

This repository uses [git-bolt 5.1.0](https://github.com/servil-software-factory/git-bolt/releases/tag/v5.1.0%2Bb3-419p3zgycyk9zka1c2k0vrafaxp3hwsryavse6wvcs2wgnctrv40) to check the integrity of its Git history.

## Verification

The [Git Bolt integrity workflow](../.github/workflows/git-bolt-verify.yml) runs on pushes to `main`, pull requests, manual runs and a daily schedule at 12:43 UTC. It checks out all history and tags with read-only access, checks the release binary against its pinned SHA-256 digest and runs `git bolt verify --no-shallow`.

Git Bolt compares repository objects with earlier observations in its Notebook and checks existing anchors and stamps. Only successful runs on `main` can save the Notebook. Pull requests can read the baseline. If GitHub evicts the cache, the workflow reports the missing baseline and the next successful run on `main` saves a fresh one. Preserve evidence of any mismatch and investigate before making changes.

## Optional merge stamping

A collaborator with write, maintain or admin access can comment `/bolt-merge` or `/bolt-merge squash` on an open, non-draft pull request that meets GitHub's merge requirements. The [pinned merge workflow](https://github.com/servil-software-factory/.github/blob/952d28c7d749c0a8d56fb17ffb46e0d1092caede/.github/workflows/bolt-merge.yml) verifies the caller and pull request, stamps the merge or squash commit and verifies the result. Ordinary merges and direct pushes remain unstamped by this workflow.

## Updates

A separate scheduled task checks [stable releases](https://github.com/servil-software-factory/git-bolt/releases) daily around 8 AM Eastern. It updates the release URL and checksum in the verification workflow, the upstream commit in [bolt-merge.yml](../.github/workflows/bolt-merge.yml) and this document. Automatic merges require compatible versions, passing checks and compliance with repository rules.
