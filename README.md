# Publishing House Mono repo workspace template

This repository is the source for every Mono repo Publishing House creates.
One folder per template variant; Publishing House copies the chosen folder
into each new repository at its root, nothing else:

- `standard-agnosticv/` — the template for a normal (non-Zero Touch)
  catalog item: the Showroom structure, the example OpenShift and RHEL
  automation and the workspace guidance.
- `zt-agnosticv/` — the template for a Zero Touch catalog item: the Zero
  Touch lab layout (`config/instances.yaml`, `content/`,
  `runtime-automation/`, `setup-automation/`, `utilities/`).

Both folders are released together under one tag. `VERSION` in each folder
carries the same workspace version and is raised together. Nothing at this
root is copied into a Mono repo.

Publishing is a manual operator step, not done by Publishing House or its
tests. See `docs/operations/mono-repo-template.md` in `rhpds/publishing-house`
for the procedure.
