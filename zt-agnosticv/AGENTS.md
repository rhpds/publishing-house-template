# Mono repo for `{{ ph.repo_full_name }}`

This repository is the Mono repo for a Zero Touch RHDP catalog item.
Publishing House created it from the `zt-agnosticv/` workspace template. The
requester and the approved collaborators hold Write; Publishing House owns
repository creation and collaborator grants.

## Where things are

- `config/instances.yaml` — the lab's instance list: the machines to create,
  their images, memory, cores, disk sizes, networks and tags. Edit it here; it
  is the lab definition. `config/networks.yaml` and `config/firewall.yaml`
  define the lab's networks and its egress/ingress rules.
- `content/` — the Showroom lab content (Asciidoc, Antora). Edit the pages
  under `content/modules/ROOT/pages/`; the example pages are a working guide
  to the format, not your lab. `content/antora.yml` configures the Antora
  component.
- `site.yml`, `ui-config.yml` — Showroom build and tab configuration.
- `runtime-automation/` — per-module automation run while the lab is in use.
  `main.yml` is the playbook entrypoint; `module-NN/` holds the
  `setup-host1.sh` / `solve-host1.sh` / `validation-host1.sh` scripts for the
  matching content module.
- `setup-automation/` — scripts run once when the lab provisions.
- `utilities/` — lab lifecycle helpers for local work (`lab-build`,
  `lab-serve`, `lab-stop`, `lab-clean`).
- `README.adoc` — the upstream Zero Touch template's getting-started guide.
- `RELEASING.md` — how to cut a release. `VERSION` — the workspace version.

Files carry their own templating (Ansible, shell, AsciiDoc, Antora), which is
left untouched. Publishing House substitutes `{{ ph.repo_full_name }}` in
`AGENTS.md` and `site.yml` at creation time; nothing else is substituted, and
requester text never reaches these files.

## How to work

- Run the repository's checks before asking for review. A failing check means
  the change is not done.
- Do not create a second repository for this item. Ask for access through
  Publishing House rather than editing files here.
- Release tags follow `RELEASING.md`. They are immutable.
