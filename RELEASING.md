# Releasing

A release is an annotated tag on the default branch:

```bash
git tag -a vMAJOR.MINOR.PATCH -m "Release vMAJOR.MINOR.PATCH"
git push origin vMAJOR.MINOR.PATCH
```

- Use semantic versions: `v1.0.0`, `v1.1.0`, `v1.1.1`.
- The first release of a new repository is `v1.0.0`.
- Release tags are immutable. Publishing House applies a tag ruleset that blocks
  deleting or moving a `v*` tag once it exists. If a release is wrong, cut a new
  patch release; never move the tag.
- The workspace version is in `VERSION`.
