# Contract dependency policy

Use the [contract preset](../contract.json) alongside the [common preset](common-policy.md). It adds no approval, grouping, or PR-limit rules of its own, so the common policy still applies.

## Annotated version pins

Contract repositories build Gno and other tools from a version pinned in a Makefile. The preset lets Renovate update such a pin when it is annotated:

```make
# renovate: datasource=github-tags depName=gnolang/gno
GNO_VERSION ?= v1.9.0
```

- The `# renovate:` comment must be on the line directly above the variable.
- The variable name must end in `_VERSION` and use `=` or `?=`. The value is read up to the next whitespace.
- `datasource` and `depName` are Renovate's datasource and dependency name for the pinned project.
- The preset reads `Makefile` and `*.mk` files. Variables without the annotation are ignored, so refs such as `GNOSWAP_VERSION ?= main` keep their value.

Pin a release tag rather than a branch or a bare commit SHA. Renovate compares a tag with newer releases; a branch name or a bare SHA has no version to compare.

## Gno releases

For `gnolang/gno`, the preset follows only stable `vX.Y.Z` tags. Release candidates such as `v1.9.0-rc.2` and the `chain/*` and temporary tags in the same repository are ignored.

- Merging stays manual. Automerge is disabled and the PR body says to merge only after Gno.land mainnet runs the release. A release is published before the mainnet upgrade height, so a new PR can open while mainnet is still on the previous version.
- Ordinary major updates keep the common preset's Dependency Dashboard approval.
- Anything that resolves the pin to a commit, for example CI cache keys, must peel annotated tags (`git ls-remote <repo> refs/tags/<tag>^{}`). `git ls-remote` returns the tag object's SHA, not the commit's, for an annotated tag, and `gnolang/gno` release tags are annotated.

The Go preset's `github.com/gnolang/gno` module rule is separate: it covers `go.mod` dependencies, not this Makefile pin.
