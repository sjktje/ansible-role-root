# Root Account

An Ansible role for managing the root account on OpenBSD, FreeBSD, Debian and
Fedora. It enforces the account's password hash, login shell, home directory,
and home ownership and permissions. SSH-key management is optional.

## Requirements

- Gather facts before running the role, using `gather_facts: true` or an earlier
  `ansible.builtin.setup` task.
- Run with root privileges, either by connecting as root or using `become: true`.
- Install the `ansible.posix` collection on the controller for SSH-key management:

```console
ansible-galaxy collection install ansible.posix
```

There are no dependencies on other roles. Secret-manager lookups are optional
and configured in inventory; the role does not retrieve secrets itself.

## Role Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `root_account_password_hash` | Required; no default | Complete password hash compatible with the target OS. |
| `root_home_directory` | `/root` | Root's home directory. |
| `root_home_permissions` | `'0700'` | Permissions applied to root's home directory. Use a quoted mode. |
| `root_home_group` | OS-dependent | Group ownership of root's home and managed SSH paths. |
| `root_shell_path` | OS-dependent | Absolute path to root's login shell. The shell must already be installed. |
| `root_install_ssh_keys` | `false` | Whether to manage root's SSH directory, authorised-keys file and listed keys. |
| `root_account_keys` | `[]` | List of SSH public keys to add or remove. |

The home directory and managed SSH paths are owned by root. The root account is
managed with UID `0` and primary group ID `0`.

### OS Defaults

The role loads variables for the target distribution, falling back to its OS
family. Only the four distributions below are currently accepted.

| Distribution | `root_shell_path` | `root_home_group` |
| --- | --- | --- |
| OpenBSD | `/bin/ksh` | `wheel` |
| FreeBSD | `/bin/csh` | `wheel` |
| Debian | `/bin/bash` | `root` |
| Fedora | `/bin/bash` | `root` |

Override the public variables in inventory as needed. Variables prefixed with
`_root_` are internal OS defaults and should not be set directly.

## Password Configuration

Set `root_account_password_hash` to a complete, precomputed password hash, not a
plaintext password. The role requires a non-empty string but does not validate
the hash format or its compatibility with the target OS.

Use bcrypt (also referred to as Blowfish) for OpenBSD and a compatible format,
such as SHA-512 crypt, for the other supported systems. Inventory is responsible
for selecting the appropriate hash.

For example, use SHA-512 by default and override it for the `openbsd` group:

```yaml
# group_vars/all/vars.yml
root_account_password_hash: "{{ vault_root_password_sha512 }}"
```

```yaml
# group_vars/openbsd/vars.yml
root_account_password_hash: "{{ vault_root_password_blowfish }}"
```

Define `vault_root_password_sha512` and `vault_root_password_blowfish` in encrypted
Ansible Vault inventory files. Hosts must belong to the `openbsd` inventory group
for its override to apply; OS facts do not automatically create inventory groups.

Alternatively, fetch a precomputed hash from a custom field in 1Password:

```yaml
# group_vars/all/vars.yml
root_account_password_hash: >-
  {{ lookup('community.general.onepassword',
            'Root account', field='sha512') }}
```

```yaml
# group_vars/openbsd/vars.yml
root_account_password_hash: >-
  {{ lookup('community.general.onepassword',
            'Root account', field='blowfish') }}
```

The 1Password examples additionally require the `community.general` collection
and a configured, authenticated 1Password CLI on the controller. Keep the password
and both derived hashes synchronised when rotating them. Treat hashes as
sensitive data too: they can be used for offline password cracking.

The role uses `update_password: always`, updating the account only when its hash
differs from the supplied value. Password rotation therefore takes effect on the
next run. A password changed manually on a host will also be reset to the supplied
hash on the next run.

## SSH Keys

Enable SSH management and supply public keys through inventory:

```yaml
root_install_ssh_keys: true
root_account_keys:
  - key: "{{ lookup('ansible.builtin.file', 'ssh_keys/admin.pub') }}"
  - key: "{{ lookup('ansible.builtin.file', 'ssh_keys/automation.pub') }}"
    options: 'restrict,command="/usr/local/sbin/backup"'
  - key: "{{ lookup('ansible.builtin.file', 'ssh_keys/retired.pub') }}"
    state: absent
```

File lookups read public-key files on the controller. Keys can also be literal
public-key strings or values returned by an inventory lookup such as 1Password.
Supply public-key text, not private keys or secret-manager item names.

| Entry Field | Default | Purpose |
| --- | --- | --- |
| `key` | Required | SSH public-key text. |
| `options` | Omitted | Authorised-key options, supplied as a comma-separated string. |
| `state` | `present` | `present` to install the key; `absent` to remove it. |

When enabled, the role creates and enforces ownership and permissions on:

| Path | Owner | Group | Permissions |
| --- | --- | --- | --- |
| `{{ root_home_directory }}/.ssh` | `root` | `root_home_group` | `0700` |
| `{{ root_home_directory }}/.ssh/authorized_keys` | `root` | `root_home_group` | `0600` |

These paths are managed even when `root_account_keys` is empty. An existing
`authorized_keys` file is preserved; a missing file is created empty. Listed keys
are then added, updated or removed.

Unlisted keys are retained. Removing an entry from `root_account_keys` does not
remove the installed key; use `state: absent` explicitly. Setting
`root_install_ssh_keys: false` skips all SSH tasks without removing existing keys
or undoing earlier permission changes.

The role does not configure `sshd`. Its configuration must permit the intended
authentication method and read the managed `authorized_keys` location.

## Example Playbook

With the role available as `root` in Ansible's role search path (for example, as
`roles/root`), and the required password hash supplied through inventory:

```yaml
---
- name: Configure root accounts
  hosts: all
  gather_facts: true
  become: true
  roles:
    - role: root
```


## Licence

BSD 3-Clause.
