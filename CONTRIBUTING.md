# Contributing

## Swarm workers

Automated workers (the familia swarm) may pick up issues here.

- A worker only takes an issue that has the `swarm-approved` label. The repository owner adds it; nobody else should.
- A worker marks the issue it holds with a `claimed:<runner>` label and a claim comment, works on a branch named `swarm/<runner>/<issue-number>`, and opens a draft pull request for review. It never merges, never pushes to the default branch and never force-pushes.
- Keep issues small and well defined: one change, how to check it, which files.
- Workers run at low priority and may be slow; a pull request is a proposal, not a promise of a release.
