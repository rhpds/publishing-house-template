# Generate SSH Keypair Role

Generates an SSH keypair and stores both keys (private and public) in an OpenShift Secret. The private key is never logged: every task that handles it sets `no_log: true`.

## Usage

```yaml
- name: Generate SSH keypair
  vars:
    ssh_keypair_namespace: "my-namespace"
    ssh_keypair_secret_name: "my-ssh-key"
  ansible.builtin.include_role:
    name: generate-ssh-keypair

# Both keys are now in Secret my-namespace/my-ssh-key (id_rsa, id_rsa.pub).
# The private key is also available as the ssh_private_key variable, but do
# not copy it into a ConfigMap or userinfo - those are displayed to users.
```

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ssh_keypair_namespace` | `default` | Namespace for the keypair secret |
| `ssh_keypair_secret_name` | `ssh-keypair` | Name of the secret |
| `ssh_keypair_type` | `rsa` | Key type (rsa, ed25519, etc.) |
| `ssh_keypair_size` | `4096` | Key size in bits |
| `ssh_keypair_comment` | `generated-by-ansible` | Comment added to the key |

## no_log and the private key

Every task that generates, reads, decodes, stores or passes the private key sets `no_log: true`:

- `Generate SSH keypair` - the module result contains the private key
- `Read private key` - slurs the key file
- `Set SSH key facts` - decodes the key into `ssh_private_key`
- `Create secret with SSH keypair` - writes the key into the Secret

If you add tasks that consume `ssh_private_key` (or the Secret's `id_rsa`), set `no_log: true` on them too. Never put the private key in a ConfigMap, in userinfo, or in debug/output messages - read it at need via the Secret instead.

## Output Variables

After running this role, the following variables are available:

- `ssh_private_key` - The full private key (sensitive; use only into no_log'd tasks)
- `ssh_public_key` - The public key (single line)

## Requirements

This role requires the `community.crypto` collection:

```yaml
# requirements.yml
collections:
  - community.crypto
```
