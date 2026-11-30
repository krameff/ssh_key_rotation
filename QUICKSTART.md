# Quick start

Rotate your first key in five minutes. For the full detail, see [README.md](README.md).

> **Try it on a disposable host first.** A VM you can snapshot and roll back is ideal. The
> playbook is built not to lock you out, but SSH lockouts are painful enough to be worth the
> dry run.

## 1. Install

```bash
ansible-galaxy collection install krameff.ssh_key_rotation
ansible-galaxy collection install ansible.posix
```

## 2. Generate the new key

```bash
ssh-keygen -t ed25519 -f ./new_id_ed25519 -C "your-email@example.com"
```

On a RHEL-family host in FIPS mode, use `-t ecdsa -b 521` instead: the FIPS crypto-policy does
not accept ed25519 keys. The playbook checks this for you and stops safely if it is wrong. On an
AlmaLinux or Rocky Linux host in FIPS mode it also stops until you set
`ssh_key_rotation_accept_fips_validation_gap: true`, since FIPS mode there is not FIPS 140-3
validation; see [PQC.md](PQC.md#fips-mode-is-not-fips-validation).

## 3. List your hosts

Create `inventory.ini`. The playbook rotates the `rotate` group.

```ini
[rotate]
prod-web-01 ansible_host=10.0.1.10 ansible_user=ubuntu
prod-db-01  ansible_host=10.0.2.10 ansible_user=ec2-user
```

## 4. Point at your keys

Create `rotation_vars.yml` with four paths. They are files on **your** machine, not the targets.

```yaml
old_private_key:     "~/.ssh/id_old"          # the key you can log in with today
old_public_key_file: "~/.ssh/id_old.pub"
new_private_key:     "./new_id_ed25519"       # the key you want to end up with
new_public_key_file: "./new_id_ed25519.pub"
```

## 5. Rotate

```bash
ansible-playbook krameff.ssh_key_rotation.rotate \
  -i inventory.ini -e @rotation_vars.yml --ask-become-pass
```

What happens, in order:

1. **Validate**, on your machine only. Checks the key paths, type and strength before any host is touched.
2. **Install**, over the *old* key. Adds the new key alongside the old one and makes sure sshd
   accepts it.
3. **Verify**, over the *new* key. Proves the new key works, and only then removes the old key and disables password login.

The old key is never removed until the new one has logged in. If anything fails after that, the
playbook undoes its changes and tells you exactly what it undid.

## 6. Confirm

```bash
ssh -i ./new_id_ed25519 ubuntu@10.0.1.10
```

Once that works, the old private key can go:

```bash
rm ~/.ssh/id_old
```

## Common tweaks

Add these to `rotation_vars.yml`:

```yaml
ssh_key_rotation_disable_password_auth: false   # leave password login enabled
ssh_key_rotation_disable_kbd_interactive: false # leave keyboard-interactive enabled
ssh_key_rotation_make_exclusive: true           # leave ONLY the new key in authorized_keys
ssh_key_rotation_target_user: "ubuntu"          # rotate a specific account
```

## If something goes wrong

Each of these either stopped before changing anything, or rolled back.

| Message | What it means |
|---------|---------------|
| `Missing required variables` | One of the four paths is unset. Nothing has run yet. |
| `does not match new_public_key_file` | Your new private and public keys are not a pair. Check both paths. |
| `FIPS validation gap` | An AlmaLinux or Rocky Linux host is in FIPS mode, but its community packages are not FIPS 140-3 validated. Set `ssh_key_rotation_accept_fips_validation_gap: true` if that is acceptable. Stopped before touching anything. |
| `crypto-policy would reject the new key entirely` | The host will not accept this key type, commonly ed25519 under FIPS. Generate an ECDSA or RSA key. Changes were rolled back. |
| UNREACHABLE on `Verify \| New KEY \| Gather facts` | The new key could not log in, so the old key was left alone. Check the `new_private_key` path. The install step's additions stay in place. |
| `still reports password authentication as ENABLED` | A file in `/etc/ssh/sshd_config.d/` is turning password login back on. Fix it there, or set `ssh_key_rotation_sshd_dropin_prefix: "01"` so the role's file wins, and re-run. Changes were rolled back. |
| `STILL ENABLED for <user>` | A `Match` block re-enables password login for the account you rotated. The role never edits `Match` blocks; amend it by hand and re-run. Changes were rolled back. |
| `never finished or put it back` | An earlier rotation on this host left its crypto policy applied. Run the `update-crypto-policies --set` command in the message and re-run. Stopped before touching anything. |
| `Permission denied` during install | The old key or `ansible_user` is wrong. Re-run with `-vvv`. |

Still stuck? See [Troubleshooting](README.md#troubleshooting) in the README.

## Next steps

- [README.md](README.md) for every option and what happens when something fails
- [PQC.md](PQC.md) to turn on post-quantum key exchange
- [CHANGELOG.md](CHANGELOG.md) for what has changed
