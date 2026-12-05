# Agent notes

- PRs merge by squash only (this repo's Default Ruleset), and the org ruleset needs one approving review from someone other than the PR's opener, with every review thread resolved.
- Tag a release (`vX.Y.Z`, annotated) on the squash commit on `main` after its PR merges, not on the PR branch, whose commits aren't on `main` after the squash. How callers pin it: the header of `gitleaks.yaml`.
- A release tag pushed before the merge has to be moved onto the squash commit (`git tag -fa vX.Y.Z -m vX.Y.Z <main sha>`, `git push -f origin refs/tags/vX.Y.Z`), and only before any caller pins it: a moved tag no longer matches the pinned commit in callers' `# vX.Y.Z` comments.
