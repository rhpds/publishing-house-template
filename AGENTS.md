# Mono repo for `{{repo_full_name}}`

This repository is the Mono repo for an RHDP catalog item. Publishing House
created it from the workspace template. The requester and the approved
collaborators hold Write; Publishing House owns repository creation and
collaborator grants.

## Where things are

- `automation/` — where the Ansible roles and playbooks that provision the
  item go; create it when you add automation.
- `content/` — where the Showroom content goes; create it when you add content.
- `RELEASING.md` — how to cut a release. `VERSION` — the workspace version.

## How to work

- Run the repository's checks before asking for review. A failing check means
  the change is not done.
- Do not create a second repository for this item. Ask for access through
  Publishing House rather than editing files here.
- Release tags follow `RELEASING.md`. They are immutable.
