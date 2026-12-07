# Changelog

## [0.10.0] - Unreleased

### Fixed

- With `ssh_key_rotation_rollback_remove_new_key: true`, a failed verify stage could delete the new key after testing only the new key, leaving the host relying on an old key nobody had checked. The new key is now removed only after the old key itself logs in. If `old_private_key` is not given to the verify play, the new key is kept and the message says why.
- A failed key-exchange check in the verify stage (`ssh_key_rotation_pqc_require_effective`) stopped the run without rolling back, leaving the new key, the drop-in and any crypto-policy change in place. It now rolls back like any other verify failure. A missing `new_private_key` now also rolls back instead of just stopping.
- Running the verify stage again on its own, after a rotation had already finished, could roll back that finished rotation if it failed: put the retired key back, delete the drop-in and revert the crypto policy. It now undoes only what that verify run itself changed.
- If a rotation never finished and left its crypto policy applied, the next install erased the record of the original policy, so it could never be restored automatically. The install now stops first and tells you how to put the policy back. Set `ssh_key_rotation_allow_unfinished_previous_run: true` to keep the applied policy and carry on. Hosts last rotated with an older release are not affected.
- The check that a crypto-policy change cannot lock this playbook out compared the new policy with what your machine's ssh was built with (`ssh -Q`), not with what its config allows. A control node whose `ssh_config` or own crypto policy turned an algorithm off could pass the check and then be locked out the moment the policy was applied. It now uses the client's real settings (`ssh -G`, with the same options Ansible passes), and falls back to `ssh -Q` with a warning. The ssh checks also use the ssh program Ansible is configured to use.
- FIPS mode was detected from the English text of an error message, so on a host without the kernel FIPS flag and a non-English locale it was wrongly treated as being in FIPS mode, and every non-FIPS algorithm was refused. It now checks whether the flag exists.
- On a control node in FIPS mode, the check on requested algorithms said sshd would reject them, although only the control node's ssh client uses them there. The message now says so, and CA signature algorithms, which the client never uses, are no longer checked there.
- If applying the crypto policy itself failed, the rollback warned that the policy had been changed and "changed by something else since". It now says the policy is unchanged and there is nothing to put back.
- The rollback messages were wrong in a few cases: "NO credential could authenticate" when only the old key failed and the new key still works; nothing said when the crypto policy was deliberately left in place; an empty `old_private_key` could be counted as a successful check.

### Added

- `ssh_key_rotation_allow_unfinished_previous_run` (default `false`). A successful verify stage now records the rotation as `complete` in the host's state file.
- The `rollback` molecule scenario now connects over real SSH, so it tests the rollback's own login checks. Before, those checks always failed in the containers and the scenario passed anyway. It also covers the fixes above, and a crypto policy that cannot be applied.

### Documentation

- The "What works where" table moved from the README to PQC.md.
- README, QUICKSTART and PQC.md rewritten in plain language. The README is about half its old length, and its description of the install and verify steps now matches what the role does (it writes its own files in `sshd_config.d` and never sets `AuthorizedKeysFile`).
- The example new key is now called `new_id_ed25519` (was `pwc_id_ed25519`).

## [0.9.2] - 2026-10-15

### Fixed

- A crypto-policy change could lock every modern client out of a FIPS-mode host: on AlmaLinux 10.1, `TEST-PQ` made sshd advertise ML-KEM and then reject it, and because `update-crypto-policies` restarts sshd, no rollback could run. The desired policy is now rendered and checked before anything is applied. See [FIPS-mode hosts](PQC.md#fips-mode-hosts).
- All crypto-policy checks now run before the install stage changes anything, so a stop leaves the host exactly as it was found. A missing module used to be caught only after the new key and drop-in were written.
- Rollbacks now put back a crypto-policy the run changed. The docs already said so; the code never did. Only a change made by the same run is undone, and only if nobody has changed the policy since. In the verify stage this happens once the old key is back, and the run's policy is re-applied if no key works under the old one.
- A failed run could undo an earlier successful run's work: drop-in and crypto-policy records left in the state file were acted on by the next run's rollback. The install stage now clears them when it starts.
- The verify-stage rollback could die half way without SSH multiplexing: it restored an `authorized_keys` without the new key the play was connected with, so the next connection was refused and nothing after it ran. It is now one write containing both keys; in `ssh_key_rotation_rollback_remove_new_key` mode the new key is removed last, once the old key is proven.

### Changed

- Every rotation, PQC or not, now stops on an AlmaLinux or Rocky Linux host in FIPS mode until `ssh_key_rotation_accept_fips_validation_gap: true` is set.
- A requested PQC algorithm that never takes effect now fails the install stage and rolls back. It used to warn and then complete with every connection silently falling back to a classical algorithm, which on RHEL-family hosts is what happens when algorithms are requested without managing the crypto-policy. Set `ssh_key_rotation_pqc_require_effective: false` for the old behaviour.
- Before removing the old key, the verify stage proves the requested key exchange is really negotiated, on a fresh connection that offers only those algorithms.
- Corrected docs: AlmaLinux 10.1's `FIPS` policy has no SSH post-quantum key exchange; EL10 has no `PQ` module because its base policies already enable ML-KEM; RHEL 10.2 adds NIST-curve ML-KEM hybrids for OpenSSH in FIPS mode and makes `FUTURE` ML-KEM-only; OpenSSH 10.6 ships a post-quantum signature algorithm.

### Added

- Stops, each with an override, for conflicts found before any change:
  - FIPS mode on AlmaLinux or Rocky Linux, whose community packages are not FIPS 140-3 validated: `ssh_key_rotation_accept_fips_validation_gap`. See [FIPS mode is not FIPS validation](PQC.md#fips-mode-is-not-fips-validation).
  - Algorithms or a policy outside a FIPS-mode host's `FIPS` policy: `ssh_key_rotation_allow_non_fips_algorithms`.
  - A policy leaving only post-quantum key exchange, such as RHEL 10.2's `FUTURE`, which cuts off every client without PQC support: `ssh_key_rotation_allow_pqc_only_kex`.
  - A policy this playbook's own ssh client could no longer connect under: no override, since the run would lock itself out. See [Policies that cut clients off](PQC.md#policies-that-cut-clients-off).
- `ssh_key_rotation_pqc_require_effective` (default `true`).
- `extensions/vhs/`: live PQC test scenarios against real VMs, run from podman control nodes, a VHS tape that replays and records them, `pqc_matrix.sh`, which runs them all plus negative proofs unattended, and `scenario_frames.sh`, which saves each scenario's final screen from the recording. Not included in the collection build.
- README: FIPS and PQC at a glance table, what works and what the role refuses, per platform.

## [0.9.1] - 2026-08-13

Added role README.md to satiffy galaxy collection requirements

## [0.9.0] - 2026-08-11

First release. Nothing was published before this, so the entries below record how the
collection was built rather than changes to anything anyone was running. If you are
picking it up for the first time, the README describes the shipped behaviour directly.

### Added

#### Core rotation

- Three-stage key rotation via a proper role: install the new key, verify it works, then remove the old key and disable legacy auth.
- Cross-OS support for Debian/Ubuntu and RHEL/Fedora-family hosts, zero-downtime (reload not restart).
- Pre-flight validation of key paths, new key type/size, and key pair match, before touching any host.
- Install stage hard-fails if `sshd -T` will not actually accept the new key's algorithm, parsing `PubkeyAcceptedAlgorithms` rather than matching a substring of the output.
- New-key authentication checks force `meta: reset_connection` first, so a stale multiplexed connection opened with the old key cannot make the check meaningless.
- `Match` block detection in `sshd_config`.
- Automatic backup of `authorized_keys` and `sshd_config` before every edit.
- Automatic rollback in the verify stage if old-key removal or auth cleanup fails.
- Stricter old-key validation (files exist, key parses); warns if old and new keys are identical.
- Opt-in PQC/hybrid algorithm negotiation (off by default), plus RHEL/Fedora crypto-policy management, including the `BASE:MODULE` syntax (e.g. `FIPS:PQ`) with a check that the module exists first. See [PQC.md](PQC.md).
- `ssh_key_rotation_pqc_key_types` allowlist slot, reserved for future PQC key types.
- All role variables use an `ssh_key_rotation_` prefix.
- `ansible.cfg`, so the role is found locally without installing the collection.
- `.gitignore` excludes generated private keys.

#### Release and project files

- Release workflow: tagging `v*` builds the collection and publishes it to Galaxy, needs a `GALAXY_API_KEY` secret.
- Release workflow fails the build if the tag doesn't match the version in `galaxy.yml`.
- Releases attach the collection tarball to a GitHub Release and attest its build provenance, so it can be traced back to this repository.
- `CONTRIBUTING.md`, covering setup, the required checks and the pull request checklist.
- `SECURITY.md`, with a private disclosure route for anything that could leave a host unreachable.
- GitHub issue forms and a pull request template under `.github/`.
- Pre-commit configuration for secret detection, whitespace, YAML and ansible-lint.
- `rotation_vars.example.yml`: copy it, fill in your key paths, and pass `-e @rotation_vars.yml` instead of four separate `-e` flags.

#### Safety checks

- Verify stage confirms with `sshd -T` that password and keyboard-interactive logins really were turned off, rather than trusting the config edit.
- Verify stage confirms the lock-down applies to the rotated user specifically, via `sshd -T -C`, catching a `Match` block that re-enables password login for exactly that account.
- Verify stage checks `authorized_keys` ownership and permissions still satisfy sshd's `StrictModes`, on both the success and rollback paths.
- Install stage reads the effective `AuthorizedKeysFile` and fails if the host does not read keys from the user's own `~/.ssh/authorized_keys`, rather than installing a key somewhere sshd will never look.

#### Rollback

- The install stage now rolls back too. A failure there - the crypto-policy guard refusing a key type, for instance - undoes the new key and this role's configuration instead of leaving them behind.
- A rollback restores the old key. Both stages put `authorized_keys` back as it was before the run, and by default leave the new key alongside it, so the host never ends up depending solely on the old key still working.
- `ssh_key_rotation_rollback_remove_new_key` (default `false`) restores `authorized_keys` exactly, removing the new key. The old key is proven to work first, and the new key is kept if that proof fails.
- The role records what it changed on each host in `/etc/ansible/facts.d/ssh_key_rotation.fact`, so a rollback undoes exactly that, and so the verify stage can roll back install-stage changes even when run on its own. Left in place after a run as a record of what happened.

#### Variables

- `ssh_key_rotation_sshd_dropin_prefix` (default `"99"`) and `ssh_key_rotation_sshd_dropin_dir`: control where the role writes its configuration. Lower prefixes win, because sshd keeps the first value it sees for a keyword.
- `ssh_key_rotation_manage_sshd_dropin` is deprecated in favour of the prefix variable, but still honoured; it is equivalent to a prefix of `01`.
- `ssh_key_rotation_check_match_blocks` (default `true`) enables the per-user `Match` block check.

#### Testing

- New `nonroot` Molecule scenario rotates a non-root user, and `rollback` now does too. The previous root-only scenarios could never catch a file-ownership mistake, because when the target is root, root-owned is the correct outcome.
- Molecule fails if a container goes missing from the generated inventory, instead of quietly testing fewer hosts than it claims.
- Reusable test-harness agent definitions under `.claude/agents/`, carrying the rules that stop a test lying: never prove connectivity over a multiplexed connection, and never report "refused" when the honest answer is "could not connect".

### Changed

- On any host with an `Include` line (OpenSSH 8.2+, so every currently supported distribution) the role writes its settings to drop-ins under `/etc/ssh/sshd_config.d/` and no longer edits `/etc/ssh/sshd_config` at all, so rolling back is deleting a file rather than restoring someone else's config. Two files are used - one per stage - so a verify-stage rollback cannot delete install-stage settings an earlier run established. Older hosts keep the marked-block behaviour, backed up first. This does add files to `/etc/ssh/sshd_config.d/`, which config-drift tooling such as AIDE or Tripwire will notice.
- The role no longer sets `AuthorizedKeysFile`. Forcing it would have overridden a central key store at drop-in precedence, stripping key access from every other user on the host while the rotated user kept working.
- QUICKSTART and README rewritten around the vars file, with the repeated four-flag command replaced by a single example, plus a Limitations section and the new failure messages.
- Post-quantum documentation moved out of README into [PQC.md](PQC.md), leaving a short pointer behind.
- Molecule scenarios moved from `molecule/` to `extensions/molecule/`, which also corrects the relative roles path.
- Molecule test images install `openssh-server` at build time rather than during prepare.
- Molecule scenarios share one `extensions/molecule/resources/Dockerfile.j2` and one `resources/prepare.yml`; each scenario's `prepare.yml` is a short wrapper supplying only its own keypairs and which one to pre-authorize.
- Root's Ansible `remote_tmp` directory is created during the image build instead of by an entrypoint wrapper, so it exists before the container starts and `molecule-entrypoint.sh` is gone.
- Molecule platform definitions use a YAML anchor rather than repeating three near-identical blocks per scenario.
- Molecule test sequences start with `dependency` and `destroy`, so collection dependencies install the same way locally and in CI, and a container left behind by an aborted run cannot be reused with keys already in its `authorized_keys`.
- The Molecule workflow also runs weekly, so drift in the `:latest` test images surfaces on its own build rather than on an unrelated pull request.
- `build_ignore` still pointed at `molecule/`, so the scenarios were being shipped in the artifact; it now excludes `extensions/molecule` plus `.github`, `.claude`, `.cursor`, `.ansible`, `.mcp.json`, `inventory.ini` and `rotation_vars.yml`.
- `DEVELOPMENT.md` shows how to generate throwaway keys outside the repo for manual testing, and states that behaviour may change within `0.x` until 1.0.0 ships.

### Fixed

- A failed install stage left the host carrying the new key and this role's sshd configuration while reporting that "nothing has been broken". Access was intact, but the host was not as it was found. Both are now undone.
- Rollback left the restored `authorized_keys` owned by root, which sshd ignores under `StrictModes` - so the rollback meant to save your access could lock you out instead. Ownership is now restored explicitly, using the target user's real primary group.
- Rollback connectivity checks used `ansible.builtin.ping`, whose connection is multiplexed on host, port and user rather than on the identity file, so they could pass over a socket opened with a different credential and report access that no longer existed. They now drive a real ssh client with `ControlMaster=no` and `ControlPath=none`, and force public key authentication so a client-side `ssh_config` cannot make a good key look broken.
- A failed connectivity check during rollback hid the message naming the restored backup files, exactly when you most need it. That message is now always shown.
- Every `sshd_config` setting was written with `lineinfile`, which replaces the LAST match, and `Match` blocks sit at the end of the file - so on a host with such a block both stages edited per-user policy instead of the global section, silently flipping settings like a deliberate `PubkeyAuthentication no` for one account. The role now writes drop-ins, or a block anchored to the global section on older hosts, and never edits a `Match` block. Documented under Limitations in the README.
- A drop-in under `/etc/ssh/sshd_config.d/` (cloud-init's, typically) could silently override the lock-down and leave password logins working while the run reported success. That is now caught and named.
- Verify stage rollback no longer aborts if the sshd reload fails - it finishes restoring, re-confirms access, and reports that sshd needs a manual reload. Reloads are now skipped entirely when no configuration file changed, since `authorized_keys` is read per connection and needs none.
- Timestamped backup names use `ansible_facts.date_time`, clearing a deprecation warning ahead of ansible-core 2.24.
- Boolean role variables are coerced with `| bool`, so passing them via `-e` (e.g. `-e ssh_key_rotation_disable_password_auth=false`) no longer fails on ansible-core 2.20.
- Molecule built its test inventory with concurrent appends, which could silently drop a host; it is now written in one pass and asserted complete.
- Molecule old-key-removal check matched base64 key material as a regex, so it could pass while the old key was still authorized.
- Molecule key-authentication checks ran over the container connection, which ignores SSH keys and so could never detect a failure; they now drive a real ssh client.
- Molecule idempotency check required `changed=0` from tasks that record a per-run timestamp and so can never be idempotent; it now allows those and fails on anything else.
- Molecule rollback check compared `authorized_keys` against a checkpoint taken before the install stage, demanding the rescue undo work it never performs.
- Molecule rollback "sshd is running" check hardcoded the `sshd` unit, which resolves on Ubuntu only through an alias; it now uses the same family lookup as prepare.
- Molecule set `ANSIBLE_ROLES_PATH` to a scenario-relative path, but Molecule runs with the project directory as its cwd, so it resolved outside the repo entirely and the rollback scenario could not find the role. It is now `${MOLECULE_PROJECT_DIRECTORY:-.}/roles`.
- The default scenario's first verify play was named as a new-key authentication check but runs over the container connection, which ignores SSH keys, so it could never fail; it is now named and documented as the reachability check it actually is.

### Removed

- Root-level test keypairs and `test_vars.yml` - local scratch files nothing depended on.
