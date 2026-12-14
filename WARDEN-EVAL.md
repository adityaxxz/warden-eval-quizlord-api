# Warden eval fork

A fork of the upstream project, used only to evaluate Warden (an agent that fixes breaking
changes in major dependency upgrades). The default branch `eval-base` is upstream at
`e6d63b66c8c0bb4912918a9f28e7d2882e144b54`, the commit before the maintainer upgraded `@apollo/server`. Renovate proposes that upgrade;
Warden's fixes go to `warden/*` branches and are scored against the project's own build and
tests. No pull requests are opened here (`.warden/policy.yaml`). The upstream project and its
licence are unchanged; see the original repository for the real history.
