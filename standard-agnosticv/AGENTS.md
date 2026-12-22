# Mono repo for `{{ ph.repo_full_name }}`

This repository is the Mono repo for an RHDP catalog item. Publishing House
created it from the workspace template. The requester and the approved
collaborators hold Write; Publishing House owns repository creation and
collaborator grants.

## Where things are

- `content/` — the Showroom lab content (Asciidoc, Antora). `site.yml` and
  `ui-config.yml` at the root configure the Showroom build and UI. Edit the
  pages under `content/modules/ROOT/pages/`; the example pages are a working
  guide to the format, not your lab.
- `site.yml`, `ui-config.yml` — Showroom build and tab configuration.
- `examples/openshift/` — example OpenShift automation, taken from
  `rhpds/field-sourced-content-template`: `ansible/` (a Helm chart that runs
  a Kubernetes Job with Ansible) and `helm/` (an app-of-apps chart).
- `examples/rhel/` — example RHEL automation, taken from
  `rhpds/field-sourced-content-rhel`: an Ansible collection
  (`playbooks/deploy.yml` entrypoint, `roles/`, `galaxy.yml`, `meta/`).
- `RELEASING.md` — how to cut a release. `VERSION` — the workspace version.

The examples are starting points, not working items. Publishing House ships
them as examples; it does not write your automation. Copy the one that fits
and make it yours, or delete what you do not need. Files carry their own
templating (Jinja, Helm, Ansible, AsciiDoc), which is left untouched;
Publishing House substitutes `{{ ph.repo_full_name }}` in `AGENTS.md`,
`site.yml` and the example `values.yaml`/`galaxy.yml` at creation time.

## How to work

- Run the repository's checks before asking for review. A failing check means
  the change is not done.
- Do not create a second repository for this item. Ask for access through
  Publishing House rather than editing files here.
- Release tags follow `RELEASING.md`. They are immutable.
