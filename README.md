<p align="center">
  <img src="images/ssh-key-rotation-lockup-light.svg#gh-light-mode-only" width="420">
  <img src="images/ssh-key-rotation-lockup-dark.svg#gh-dark-mode-only" width="420">
</p>

# SSH Key Rotation Collection

Replace the SSH key you log in with on many servers, without locking yourself out.

The new key is added next to the old one, then tested. The old key is removed only after the new
one has logged in. If anything goes wrong on the way, the role undoes its changes and tells you
exactly what it did.

> **Test it on a throwaway host first.** A VM snapshot you can roll back is ideal. The role is
> built not to lock you out, but no tool can know every environment, and an SSH lockout is
> painful to recover from.

New here? **[QUICKSTART.md](QUICKSTART.md)** gets you through a first rotation in five minutes.

## Contents

- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Install](#install)
- [Usage](#usage)
- [Variables](#variables)
- [When something fails](#when-something-fails)
- [Good to know](#good-to-know)
- [Troubleshooting](#troubleshooting)
- [Post-quantum algorithms](#post-quantum-algorithms)
- [Reference](#reference)
- [Development and contributing](#development-and-contributing)

## How it works

A rotation runs in three steps. Each one has to succeed before the next starts.

| Step | Runs on | Connects with | What it does |
|------|---------|---------------|--------------|
| 1. Validate | Your machine only | Nothing | Checks the four key paths, the new key's type and strength, and that its private and public halves match |
| 2. Install | Each host | The **old** key | Adds the new key to `authorized_keys` and makes sure sshd will accept it. The old key stays |
| 3. Verify | Each host | The **new** key | Logs in with the new key. Only then removes the old key and, by default, turns off password login |

What you can rely on:

- **The old key is never removed until the new key has logged in.**
- **Your own sshd configuration is never edited.** The role writes its settings to its own files in
  `/etc/ssh/sshd_config.d/`, so undoing them means deleting those files. (Hosts older than
  OpenSSH 8.2 have no such directory; there the role edits a clearly marked block in
  `sshd_config`, after a backup.)
- **Every change is checked.** The role's sshd files are tested with `sshd -t` before they are
  used, and after the lock-down the role reads back what sshd is really doing (`sshd -T`), so a
  file that quietly re-enables password login is caught.
- **sshd is reloaded, not restarted,** so sessions that are already open stay open.
- **Backups and a record are kept on the host.** `authorized_keys` is backed up before every
  change, and what each run changed is written to `/etc/ansible/facts.d/ssh_key_rotation.fact`.

## Requirements

- Ansible 2.18 or later on your machine
- The `ansible.posix` collection, 1.3.0 or later
- Hosts running Debian/Ubuntu or a RHEL/Fedora-family distribution

Tested end to end on real hosts:

| OS | Notes |
|----|-------|
| Ubuntu 22.04 and 26.04 | Cloud images ship `50-cloud-init.conf` with `PasswordAuthentication yes`, which beats the role's lock-down. The verify step fails and rolls back rather than pretending; see [Drop-in files](#drop-in-files) |
| Rocky Linux 9.8 | Use an ECDSA or RSA key if the host runs the `FIPS` crypto policy, which does not accept ed25519 |
| AlmaLinux 9.8 and 10.1 | As above for `FIPS`. On a host in FIPS mode the role stops first and asks you to confirm; see [PQC.md](PQC.md#fips-mode-is-not-fips-validation) |
| openSUSE Leap 15.6 | Its default Python 3.6 is too old. Set `ansible_python_interpreter` to Python 3.7 or newer |

The container tests (`molecule`) also cover Ubuntu 22.04, Rocky Linux 9 and Rocky Linux 10, for
both `root` and a normal user.

## Install

```bash
ansible-galaxy collection install krameff.ssh_key_rotation ansible.posix
```

Offline, install from a downloaded tarball instead:
`ansible-galaxy collection install ./krameff-ssh_key_rotation-<version>.tar.gz`.

## Usage

**1. List the hosts** in an inventory group called `rotate`:

```ini
[rotate]
web-01 ansible_host=10.0.1.10 ansible_user=ubuntu
db-01  ansible_host=10.0.2.10 ansible_user=ec2-user
```

**2. Say which keys to use.** Create `rotation_vars.yml` with four paths. They are files on
**your** machine, not on the hosts.

```yaml
old_private_key:     "~/.ssh/id_old"          # the key you log in with today
old_public_key_file: "~/.ssh/id_old.pub"
new_private_key:     "./new_id_ed25519"       # the key you want to end up with
new_public_key_file: "./new_id_ed25519.pub"
```

**3. Run it:**

```bash
ansible-playbook krameff.ssh_key_rotation.rotate \
  -i inventory.ini -e @rotation_vars.yml --ask-become-pass
```

**Common changes.** Add any of these lines to `rotation_vars.yml`:

```yaml
ssh_key_rotation_target_user: "ubuntu"           # rotate this account, not ansible_user
ssh_key_rotation_disable_password_auth: false    # leave password login on
ssh_key_rotation_disable_kbd_interactive: false  # leave keyboard-interactive login on
ssh_key_rotation_make_exclusive: true            # leave ONLY the new key in authorized_keys
```

## Variables

Put any of these in `rotation_vars.yml`, or pass them with `-e`. Every default is in
[`roles/ssh_key_rotation/defaults/main.yml`](roles/ssh_key_rotation/defaults/main.yml).

### Required

| Variable | What it is |
|----------|------------|
| `old_private_key` | Path to the key you log in with today |
| `old_public_key_file` | Its public half |
| `new_private_key` | Path to the new key |
| `new_public_key_file` | Its public half |

All four are paths on your machine. They have no defaults on purpose: the validate step stops if
any is missing, before a host is touched.

### Optional

| Variable | Default | What it does |
|----------|---------|--------------|
| `ssh_key_rotation_target_user` | `ansible_user` (or your `$USER`) | The account whose `authorized_keys` is rotated |
| `ssh_key_rotation_disable_password_auth` | `true` | Turn off password login after the rotation |
| `ssh_key_rotation_disable_kbd_interactive` | `true` | Turn off keyboard-interactive login after the rotation |
| `ssh_key_rotation_make_exclusive` | `false` | Leave only the new key in `authorized_keys` |
| `ssh_key_rotation_rollback_remove_new_key` | `false` | If the verify step fails, also take the new key out again. It is only removed once the old key has logged in, which needs `old_private_key` (the playbook passes it) |
| `ssh_key_rotation_sshd_dropin_prefix` | `"99"` | Name prefix of the role's files in `sshd_config.d`. Lower wins; see [Drop-in files](#drop-in-files) |
| `ssh_key_rotation_sshd_dropin_dir` | `/etc/ssh/sshd_config.d` | Where the role writes its sshd settings |
| `ssh_key_rotation_check_match_blocks` | `true` | Check the lock-down also applies to the rotated user, catching a `Match` block that re-enables passwords for them |
| `ssh_key_rotation_accepted_key_types` | `[ED25519, ED25519-SK, ECDSA, ECDSA-SK, RSA]` | Key types allowed for the new key |
| `ssh_key_rotation_reject_key_types` | `[DSA]` | Key types always refused |
| `ssh_key_rotation_min_rsa_bits` | `3072` | Smallest RSA key accepted |
| `ssh_key_rotation_pqc_key_types` | `[]` | Extra key type names to accept, for post-quantum signature keys. See [Key checks](#key-checks) |
| `ssh_key_rotation_manage_sshd_dropin` | `false` | Deprecated. Same as setting the prefix to `"01"` |

### Safety stops you can override

Each of these stops the run **before anything is changed** and names the variable in its message.
Set one to `true` only once you understand the risk it describes.

| Variable | Stops when |
|----------|------------|
| `ssh_key_rotation_allow_unfinished_previous_run` | An earlier rotation on the host never finished and left its crypto policy applied. A new run would lose the record of the original policy. The message says how to put it back |
| `ssh_key_rotation_accept_fips_validation_gap` | An AlmaLinux or Rocky Linux host is in FIPS mode, but its community packages are not FIPS 140-3 validated. See [PQC.md](PQC.md#fips-mode-is-not-fips-validation) |
| `ssh_key_rotation_allow_non_fips_algorithms` | On a FIPS-mode host (or your machine, if it is in FIPS mode), the requested algorithms or crypto policy go beyond what FIPS allows, so connections that use them would be dropped mid-handshake. Use only with console access |
| `ssh_key_rotation_allow_pqc_only_kex` | A crypto policy would leave only post-quantum key exchange, cutting off every client without it |

One stop has no override: a crypto policy that the playbook's own ssh client could not connect
under, since the run would lock itself out.

### Post-quantum

Off by default. The variables are described in [PQC.md](PQC.md).

## When something fails

**If the new key cannot log in,** the verify step stops at its first task (`Verify | New KEY |
Gather facts`, shown as UNREACHABLE). The old key was never touched. The install step's additions
(the new key, the role's sshd file, any crypto policy) are left in place; if a crypto policy was
changed, the next run stops and asks you to deal with it first.

**If anything else fails,** the role undoes the changes, checks with a real, fresh ssh login that
you can still get in, and fails with a message listing exactly what it undid. An install failure
undoes the install step. A verify failure undoes both steps:

- The role's own files in `sshd_config.d` are removed (or put back, if one was already there).
- `authorized_keys` is restored from the backup taken before the rotation, so the old key works
  again. The install step only does this after proving the old key logs in.
- A crypto policy the run changed is put back, if nobody has changed it since. In the verify step
  this happens only once the old key is back, and the run's policy is re-applied if no key can
  log in under the old one.
- If reloading sshd fails, the rollback still finishes; the message tells you to reload it by hand.

Kept on purpose:

- **After a verify failure, the new key stays in `authorized_keys`.** You hold it, and removing it
  would mean relying on the old key alone, which may no longer work (a passphrase, an earlier
  `make_exclusive`, a crypto policy). Set `ssh_key_rotation_rollback_remove_new_key: true` to have
  it removed too; it is removed only after the old key has logged in, and kept if that check
  fails. (An install failure always removes it, once the old key is proven.)
- **The backups and the record in `/etc/ansible/facts.d/ssh_key_rotation.fact`**, as the history
  of what happened.

```mermaid
flowchart TD
    Install["Install: add the new key,
    write the role's sshd file"] --> InstallOK{"Install worked?"}
    InstallOK -->|"No"| IRB["Undo install,
    prove the old key logs in"]
    InstallOK -->|"Yes"| Gate{"Does the NEW key log in?"}
    Gate -->|"No"| Stop["Stop. Old key never touched"]
    Gate -->|"Yes"| Verify["Verify: remove the old key,
    turn off password login,
    check sshd really did it"]
    Verify --> VerifyOK{"All checks passed?"}
    VerifyOK -->|"Yes"| Done["Done. Recorded as complete"]
    VerifyOK -->|"No"| VRB["Undo verify and install,
    put the old key back,
    prove a key logs in"]
    IRB --> Failed["Fail with a list of what was undone"]
    VRB --> Failed
```

**Running the verify step again on its own** after a rotation already completed only ever undoes
what that verify run changed. It never rolls back the finished rotation.

**If a rotation never finished,** for example because the new key could not log in or the
connection dropped during a rollback, the next run checks for it. If that rotation left its crypto policy applied, the install stops
before changing anything and tells you how to put the original policy back.

## Good to know

### Drop-in files

Almost every distribution starts `/etc/ssh/sshd_config` with
`Include /etc/ssh/sshd_config.d/*.conf`, and **sshd uses the first value it sees for a setting**.
So a file in `sshd_config.d` beats the main file, and among those files the one whose name sorts
first wins.

The role writes two files there:

```
99-ssh-key-rotation.conf           # from the install step
99-ssh-key-rotation-lockdown.conf  # from the verify step
```

The `99-` prefix means **your** files still win. If one of yours turns password login back on (as
Ubuntu cloud images' `50-cloud-init.conf` does), the verify step notices, rolls back and tells you.
Then either:

- fix that file yourself and re-run, or
- let the role win by setting `ssh_key_rotation_sshd_dropin_prefix: "01"`. The catch: the role's
  file then always wins, so the check can no longer spot a conflicting file of yours.

The role never changes `AuthorizedKeysFile`. If sshd on a host does not read the user's own
`~/.ssh/authorized_keys` (for example a central key store), the install step stops and says so.

### Match blocks

A block like `Match User deploy` / `PasswordAuthentication yes` turns password login back on for
one account. The verify step checks the rotated user specifically (`sshd -T -C user=...`) and fails
if this happens. The role never edits `Match` blocks; fix them by hand and re-run. Turn the check
off with `ssh_key_rotation_check_match_blocks: false` if `sshd -T -C` misbehaves on your hosts.

The check covers the rotation's own connection only. A `Match` on something else, such as a
different source address or port, is not evaluated.

### Key checks

Before any host is touched, the validate step checks that:

1. All four key paths are set, and the old key files exist.
2. The new key's type (from `ssh-keygen -l`) is not in `ssh_key_rotation_reject_key_types`.
3. It is in `ssh_key_rotation_accepted_key_types` or `ssh_key_rotation_pqc_key_types`.
4. An RSA key has at least `ssh_key_rotation_min_rsa_bits` bits.
5. The new private and public keys really are a pair.

The install step then checks the host will accept the key's type, by reading
`PubkeyAcceptedAlgorithms` from `sshd -T`. A crypto policy can refuse a type that passed the local
checks: the `FIPS` policy refuses ed25519, for example.

OpenSSH 10.6 added a post-quantum signature key type, `ssh-mldsa44-ed25519` (keys made with the
experimental 10.4 version must be regenerated). This collection has not been tested with it. To
try one, add the type name `ssh-keygen -l` reports to `ssh_key_rotation_pqc_key_types`, and map it
to its signature algorithm in `ssh_key_rotation_key_type_signature_algorithms`.

### Limits

- **One account per run:** the one in `ssh_key_rotation_target_user`.
- **Recovery needs the connection.** A rollback runs over the connection the role already has. If
  that connection is lost at exactly the wrong moment, you need console access. This is why the
  new key is proven before the old one goes, and why a snapshot is worth taking.
- **Crypto policies are restored by name.** `update-crypto-policies --set` rebuilds its own files,
  so hand edits under `/etc/crypto-policies/back-ends/` are not brought back. Your machine's own
  policy, if the role changed it, is not restored at all. `update-crypto-policies` also restarts
  sshd itself, which is the one case where sshd is restarted rather than reloaded.
- **If `sshd -T` cannot run on a host,** the lock-down checks are skipped with a warning rather
  than rolling back a rotation that worked.

## Troubleshooting

Each failure below either happened before anything changed, was rolled back, or (if the new key
could not log in) stopped with the old key untouched. The message says which.

Two **warnings** appear on many hosts and are not failures: `Drop-in sshd config files found` and
`sshd_config contains Match block(s)`. They list files and blocks worth a look; the verify step
checks what actually matters.

**Validate step messages** (nothing has been touched):

| Message | Fix |
|---------|-----|
| `Missing required variables` | Set all four key paths |
| `is in ssh_key_rotation_reject_key_types` | The key type (DSA, for example) is blocked. Make a new key, such as `ssh-keygen -t ed25519` |
| `not in ssh_key_rotation_accepted_key_types` | Use an accepted type, or add this one to the list |
| `RSA key; minimum accepted is ... bits` | `ssh-keygen -t rsa -b 4096`, or use ed25519 |
| `does not match new_public_key_file` | The new private and public key files are not a pair. Check both paths |

**"sshd -T ... does not include any signature algorithm for a ... key"**. The host's crypto policy
will not accept this key type; usually ed25519 under `FIPS`. Check with
`sudo sshd -T | grep -i pubkeyacceptedalgorithms`. Make an ECDSA or RSA key instead
(`ssh-keygen -t ecdsa -b 521`), or change the policy with `ssh_key_rotation_manage_crypto_policy`.
The install was rolled back and the old key still works.

**UNREACHABLE on `Verify | New KEY | Gather facts`**. The new key could not log in, so the verify
step stopped before touching the old key. Check the `new_private_key` path, that it is readable,
and that the install step finished. The install step's additions are still in place.

**"sshd -T still reports password authentication as ENABLED"**. A file in `sshd_config.d` is
turning password login back on. See [Drop-in files](#drop-in-files). Or set
`ssh_key_rotation_disable_password_auth: false` to skip the lock-down. To find it:

```bash
sudo grep -rn PasswordAuthentication /etc/ssh/sshd_config.d/
sudo sshd -T | grep -i passwordauthentication   # what sshd is actually using
```

**"STILL ENABLED for <user>"**. A `Match` block turns password login back on for that account. Edit
it by hand and re-run.

**"StrictModes will ignore this file"**. `~/.ssh/authorized_keys` is not owned by the user, or others
can write to it, so sshd ignores it and refuses every key. Fix it, and the backups next to it:

```bash
sudo chown <user>:<group> ~<user>/.ssh/authorized_keys*
sudo chmod 600 ~<user>/.ssh/authorized_keys*
```

**"A previous rotation on this host ... never finished or put it back"**. See
[When something fails](#when-something-fails). Put the original policy back with the command in the
message and re-run, or set `ssh_key_rotation_allow_unfinished_previous_run: true` to keep the
current one.

**"the old key could NOT authenticate on a fresh connection after the rollback"**. The rollback
finished, but the old key did not log in afterwards. After a verify failure the new key is still
installed: check you can log in with it before closing any open session. After an install failure
(marked CRITICAL), keep existing sessions open and use the console if needed.

**"CRITICAL: after rolling back, NO credential could authenticate"**. Neither key logged in after
the rollback. Do not close existing sessions; recover from the console if needed.

**"Permission denied" during install**. The old key or the user is wrong. Re-run with `-vvv`. The
role cannot type passphrases, so a passphrase-protected key must be loaded in `ssh-agent` first.

**"Operation not permitted" running any module on a hardened host**. `/tmp` or the home directory
is mounted `noexec`. Turn on pipelining (`ANSIBLE_PIPELINING=True`), or point `ansible_remote_tmp`
at a directory that allows running programs.

Crypto policy and post-quantum messages are covered in [PQC.md](PQC.md).

## Post-quantum algorithms

Optional, and off by default. The role can turn on post-quantum and hybrid key exchange in sshd,
in the RHEL/Fedora crypto policy, and in the playbook's own ssh connections, and it proves the
algorithm is really used before the old key is removed. Everything, including which platforms
work, is in **[PQC.md](PQC.md)**.

## Reference

### What each step does

**Validate** (your machine): the [key checks](#key-checks) above; if post-quantum algorithms are
requested, that your own `ssh` supports them; and, with `ssh_key_rotation_manage_crypto_policy`,
plan and apply the crypto policy on your machine.

**Install** (each host, old key):

1. Read-only safety checks (FIPS mode, requested algorithms, any crypto-policy change). Stop on
   anything unsafe, without changing anything.
2. Stop if an earlier rotation never finished and left its crypto policy applied.
3. Back up `authorized_keys` and record the starting state.
4. Add the new key, keeping the old one.
5. Write the role's sshd file (`PubkeyAuthentication yes`, plus any requested algorithms) and
   apply any crypto policy. Test the config with `sshd -t` and reload sshd.
6. Check, from `sshd -T`, that sshd reads `~/.ssh/authorized_keys`, accepts the new key's type,
   and uses any requested algorithms.

Steps 4 to 6 roll back if any of them fails.

**Verify** (each host, new key):

1. Log in with the new key on a fresh connection. If this fails, stop.
2. If post-quantum key exchange was requested, prove it is really negotiated.
3. Back up `authorized_keys` and remove the old key (or, with `make_exclusive`, everything but the
   new key).
4. Write the lock-down file turning off password and keyboard-interactive login, and reload sshd.
5. Read back `sshd -T`, globally and for the rotated user, and check the lock-down took effect.
6. Check `authorized_keys` ownership, then log in again with the new key on a fresh connection.
7. Record the rotation as complete.

Steps 2 to 6 roll back if any of them fails.

### Files

The logic is in the `ssh_key_rotation` role. Each step connects differently, so the role has no
default entry point (`tasks/main.yml` only fails with a pointer to `tasks_from`).
`playbooks/rotate.yml` runs the steps as three plays:

```yaml
- hosts: localhost
  tasks:
    - ansible.builtin.include_role: {name: ssh_key_rotation, tasks_from: validate}

- hosts: rotate
  vars:
    ansible_ssh_private_key_file: "{{ old_private_key }}"
  tasks:
    - ansible.builtin.include_role: {name: ssh_key_rotation, tasks_from: install}

- hosts: rotate
  vars:
    ansible_ssh_private_key_file: "{{ new_private_key }}"
  tasks:
    - ansible.builtin.include_role: {name: ssh_key_rotation, tasks_from: verify}
```

If you write your own plays like this, pass the key paths with `-e` (or to every play), as
`playbooks/rotate.yml` expects. The verify step's rollback uses `old_private_key` to check the
old key logs in.

| Path | What it is |
|------|------------|
| `tasks/validate.yml`, `install.yml`, `verify.yml` | The three steps |
| `tasks/crypto_policy_plan.yml` | Read-only crypto-policy and FIPS checks, run before any change |
| `tasks/manage_crypto_policy.yml`, `crypto_policy_restore.yml` | Apply a crypto policy, and put it back on rollback |
| `tasks/state_read.yml`, `state_write.yml` | The record in `/etc/ansible/facts.d/ssh_key_rotation.fact` |
| `tasks/probe_key.yml` | Proves a key logs in, with a real ssh client and no connection reuse |
| `defaults/main.yml` | Every optional variable, with its default |

## Development and contributing

```bash
ansible-galaxy collection build .            # build the collection
molecule test -s default                     # full rotation, run twice
molecule test -s nonroot                     # the same, for a normal user
molecule test -s rollback                    # failed rotations, rolled back
```

See [DEVELOPMENT.md](DEVELOPMENT.md) for the layout and release process, and
[CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Issues and bug reports are
welcome. Pull requests are accepted from existing contributors; to become one, email
<github@krameff.com>. Security issues: see [SECURITY.md](SECURITY.md).

## License

MIT
