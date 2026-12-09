# RHEL example automation

Example Ansible collection for a Red Hat Enterprise Linux Field Asset,
taken from `rhpds/field-sourced-content-rhel`. It shows the pattern the
platform runner expects: a playbook entrypoint named in the order form,
inventory groups `bastions` and `nodes` written by the platform, and extra
vars such as `guid` and `field_asset.*`.

- `playbooks/deploy.yml` — the playbook entrypoint. Points at the example roles.
- `roles/` — `example_setup` (marker file and `/etc/motd`), `example_httpd`
  (static site) and `example_cockpit` (Cockpit with an Nginx proxy).
  `example_cockpit` writes `/etc/nginx/proxy.d/cockpit.conf` on the bastion;
  the bastion's base nginx configuration must declare
  `map $http_upgrade $connection_upgrade { default upgrade; '' close; }`
  once, in the `http` context, before the `proxy.d` include — see the
  comment in `roles/example_cockpit/templates/cockpit-proxy.conf.j2`.
- `galaxy.yml` — collection metadata for `rhpds.field_sourced_content_rhel`.
  Rename the collection and update the repository URLs before adopting it.
- `meta/runtime.yml` — `requires_ansible` for the collection.

This is a starting point, not a working item. Replace the roles with your
own automation, or switch to [the OpenShift example](../openshift/) if your
item deploys to OpenShift with GitOps.
