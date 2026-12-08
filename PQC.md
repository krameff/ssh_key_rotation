# Post-quantum SSH

Optional, and off by default. If you are not deliberately turning on post-quantum (PQC)
algorithms, you can skip this page. Start at [README.md](README.md), or
[QUICKSTART.md](QUICKSTART.md) for a first rotation.

The role can turn on post-quantum and hybrid key exchange for SSH, and it proves the algorithm is
really being used before the old key is removed. If it is not, the rotation fails and rolls back
rather than quietly falling back to a classical algorithm.

## Contents

- [Quick examples](#quick-examples)
- [What works where](#what-works-where)
- [Variables](#variables)
- [How it works](#how-it-works)
- [Crypto-policy modules](#crypto-policy-modules)
- [FIPS-mode hosts](#fips-mode-hosts)
- [Policies that cut clients off](#policies-that-cut-clients-off)
- [Troubleshooting](#troubleshooting)

## Quick examples

Add one of these to `rotation_vars.yml` and run the same command as in [Usage](README.md#usage).

**Ubuntu, Debian, or any host whose OpenSSH already offers ML-KEM:**

```yaml
ssh_key_rotation_pqc_kex_algorithms:
  - mlkem768x25519-sha256
```

**RHEL, Rocky or AlmaLinux 9.7 or later** (not in FIPS mode). On these hosts the system crypto policy
decides what sshd uses, so add the `PQ` module to whatever policy the host already has:

```yaml
ssh_key_rotation_manage_crypto_policy: true
ssh_key_rotation_crypto_policy_add_modules:
  - PQ
```

If the host runs the `FIPS` crypto policy, use an ECDSA or RSA key: that policy does not accept
ed25519.

## What works where

Post-quantum *key exchange* for SSH. "Refused" means the role stops before changing anything.
Variable names drop the `ssh_key_rotation_` prefix.

| Platform | FIPS mode | You ask for | Result | Tested |
|----------|-----------|-------------|--------|--------|
| Ubuntu 26.04, OpenSSH 10.2 | No | `pqc_kex_algorithms: [mlkem768x25519-sha256]` | Works; offered by default | Yes |
| Ubuntu 26.04 | No | The same, with an admin drop-in overriding `KexAlgorithms` | Fails and rolls back; no silent classical fallback | Yes |
| Rocky 9.8, `DEFAULT` policy | No | `crypto_policy_add_modules: [PQ]` (RHEL 9.7+) | Works; `DEFAULT:PQ`, ML-KEM negotiated | Yes |
| Rocky 9.8 | No | `[PQ]` plus `sntrup761x25519-sha512`, which `PQ` does not enable | Fails and rolls back, policy restored | Yes |
| AlmaLinux 9.8, `FIPS` policy | No | `[PQ]` | Works; `FIPS:PQ` puts ML-KEM in sshd's effective config | Yes |
| EL9 or EL10 | Yes | `FIPS:PQ`, `FIPS:TEST-PQ`, or `mlkem768x25519-sha256` | Refused: sshd would advertise it, then reject it, locking clients out | Yes, AlmaLinux 10.1 |
| AlmaLinux 10.1 | Yes | `DEFAULT` or `DEFAULT:PQ` | Refused: leaves the `FIPS` policy (and EL10 has no `PQ` module) | Yes |
| AlmaLinux 10.1 | Yes | `FIPS:NO-PQ` | Works; modules that only remove algorithms are allowed | Yes |
| EL10 | No | `pqc_kex_algorithms: [mlkem768x25519-sha256]`, no module | Expected to work: EL10 base policies already enable ML-KEM | No |
| RHEL 10.2 | Yes | `mlkem768nistp256-sha256` or `mlkem1024nistp384-sha384` | Allowed (in 10.2's `FIPS` policy); your machine's OpenSSH must offer them | No |
| RHEL 10.2 `FUTURE`, or any ML-KEM-only policy | No | That policy | Refused, since clients without PQC are cut off; `allow_pqc_only_kex: true` overrides | Yes, stand-in module on Rocky 9.8 |
| Any | Any | A policy your machine's own `ssh` could not connect under | Refused, no override | Yes, OpenSSH 9.6 control node |

On any AlmaLinux or Rocky Linux host in FIPS mode, every run also stops first on the
[FIPS validation gap](#fips-mode-is-not-fips-validation) until you confirm it.

## Variables

| Variable | Default | What it does |
|----------|---------|--------------|
| `ssh_key_rotation_pqc_kex_algorithms` | `[]` | Key exchange algorithms to turn on, such as `mlkem768x25519-sha256` |
| `ssh_key_rotation_pqc_pubkey_algorithms` | `[]` | Signature algorithms to accept, for `PubkeyAcceptedAlgorithms` and `HostKeyAlgorithms` |
| `ssh_key_rotation_pqc_ca_signature_algorithms` | `[]` | Signature algorithms for `CASignatureAlgorithms`, for SSH certificate authorities only |
| `ssh_key_rotation_manage_crypto_policy` | `false` | Also manage the RHEL/Fedora system crypto policy, on your machine and the hosts |
| `ssh_key_rotation_crypto_policy_add_modules` | `[]` | Modules to add to a host's current policy, such as `PQ`. Preferred over the next one |
| `ssh_key_rotation_crypto_policy_setting` | `DEFAULT:PQ` | A whole policy to set, replacing the current one |
| `ssh_key_rotation_pqc_require_effective` | `true` | Fail and roll back if a requested algorithm is not really in use. `false` only warns, and allows a silent classical fallback |
| `ssh_key_rotation_accept_fips_validation_gap` | `false` | Proceed on an AlmaLinux or Rocky Linux host in FIPS mode. See [below](#fips-mode-is-not-fips-validation) |
| `ssh_key_rotation_allow_non_fips_algorithms` | `false` | On a FIPS-mode host, allow algorithms or a policy outside FIPS. These lock clients out; use only with console access |
| `ssh_key_rotation_allow_pqc_only_kex` | `false` | Allow a policy that leaves only post-quantum key exchange |

Algorithms are always *added* to OpenSSH's defaults (written as `+algorithm`), so clients without
PQC support can still connect with a classical algorithm.

`ssh_key_rotation_pqc_key_types` is different: it only lets the validate step accept a
post-quantum *key type*. It does not change what is negotiated on the wire.

## How it works

For PQC to be used, it has to be allowed in several places at once. The role handles each:

| Where | What the role does |
|-------|--------------------|
| Your machine's ssh client | The validate step checks it supports the algorithms (`ssh -Q kex`, `ssh -Q key-sig`). With `manage_crypto_policy` on a RHEL/Fedora machine, it also sets the crypto policy there |
| The playbook's own connections | Adds `-o KexAlgorithms=+...` (and `PubkeyAcceptedAlgorithms`) to its ssh connections only. No file on your machine is edited |
| sshd on each host | The install step writes the algorithms to the role's own file in `/etc/ssh/sshd_config.d/` |
| The host's crypto policy | With `manage_crypto_policy`, the install step changes it, after checking the change is safe |

Then it checks the result twice:

1. **Install:** after reloading sshd, `sshd -T` must list every requested key exchange and
   signature algorithm. On
   RHEL-family hosts the crypto-policy file is read before the role's file, and sshd keeps the
   first value it sees, so algorithms usually have to come from the policy, not the role's file.
2. **Verify:** before the old key is removed, the role opens a fresh connection that offers *only*
   the requested key exchange. It passes only if post-quantum key exchange really works end to
   end. If it fails, the verify step rolls back like any other failure.

```mermaid
flowchart TD
    subgraph V["Validate - your machine"]
        Client{"Does your ssh support
        the algorithms?"} -->|"No"| StopLocal["Stop. Nothing touched"]
        Client -->|"Yes"| Args["Add them to the playbook's
        own ssh connections"]
    end
    subgraph I["Install - each host, old key"]
        Plan{"Read-only plan: FIPS mode?
        Missing module? Would anyone be locked out?"}
        Plan -->|"Problem"| Refuse["Stop. Nothing on the host changed"]
        Plan -->|"OK"| Apply["Write the role's sshd file,
        apply the crypto policy, reload sshd"]
        Apply --> Effective{"Does sshd -T list
        every algorithm?"}
        Effective -->|"No"| IRB["Roll back, including the policy"]
    end
    subgraph R["Verify - each host, new key"]
        Probe{"Does a connection offering ONLY
        those algorithms work?"}
        Probe -->|"No"| VRB["Roll back, including the policy"]
        Probe -->|"Yes"| Rotate["Remove the old key, lock down"]
    end
    Args --> Plan
    Effective -->|"Yes"| Probe
```

`update-crypto-policies --set` restarts sshd itself, so a new policy is live for the very next
connection. That is why every check that could prevent a lockout runs in the read-only plan,
**before** anything is changed, and why `sshd -t` is run again afterwards.

On success the new policy stays. On rollback the previous one is put back, if nobody has changed
it since. See [Limits](README.md#limits).

## Crypto-policy modules

`update-crypto-policies --set` takes a base policy (`DEFAULT`, `FIPS`, `LEGACY`...) optionally
followed by *modules*, written `BASE:MODULE`, for example `FIPS:PQ` or `FIPS:PQ:NO-SHA1`. A module
is added on top of the base, so `FIPS:PQ` stays FIPS everywhere except what `PQ` adds. Modules are
`MODULE.pmod` files under `/usr/share/crypto-policies/policies/modules/` (shipped by the OS) or
`/etc/crypto-policies/policies/modules/` (your own). The role checks a module exists before using
it.

Per release:

- **RHEL 9.7+ and rebuilds:** the `PQ` module adds hybrid ML-KEM key exchange and ML-DSA
  signatures. `FIPS` alone has no post-quantum key exchange; on AlmaLinux 9.8, `sshd -T` showed
  `mlkem768x25519-sha256` only after switching from `FIPS` to `FIPS:PQ`.
- **EL10:** the base policies already include ML-KEM (AlmaLinux 10.1's `DEFAULT` has
  `mlkem768x25519-sha256`), so there is no `PQ` module, through 10.2. `TEST-PQ` adds further
  experimental algorithms and is not a renamed `PQ`. From 10.1, `NO-PQ` removes ML-KEM and ML-DSA.
  EL10's `FIPS` policy leaves `mlkem768x25519-sha256` out for OpenSSH.
- **RHEL 10.2:** `FUTURE` allows *only* hybrid ML-KEM key exchange. Every client without PQC is cut
  off (Red Hat notes a `FUTURE` host cannot even reach `cdn.redhat.com`). See
  [Policies that cut clients off](#policies-that-cut-clients-off).

## FIPS-mode hosts

When the kernel is in FIPS mode (`/proc/sys/crypto/fips_enabled` is `1`), sshd only accepts what
FIPS allows, whatever its configuration offers. If the configuration offers more, sshd advertises
it and then drops the client mid-handshake:

```text
input_kex_gen_init: Key exchange type mlkem768x25519 is not allowed in FIPS mode [preauth]
```

For `mlkem768x25519-sha256` that disconnects every OpenSSH 9.9 or newer client, including the one
Ansible uses. On AlmaLinux 10.1 with `fips_enabled=1`, `update-crypto-policies --set FIPS:TEST-PQ`
did exactly this the moment it ran. Ansible sees that as UNREACHABLE, so no rollback can run, and
the host can only be reached again from a client that does not offer ML-KEM.

So on a FIPS-mode host the role refuses, before changing anything:

- **Any requested algorithm that is not in the host's own `FIPS` policy**, read from
  `/usr/share/crypto-policies/FIPS/opensshserver.txt`. Nothing is hard-coded. On a FIPS host
  without crypto policies, names built on primitives FIPS does not approve (X25519, X448, sntrup,
  Ed25519, Ed448) are refused instead.
- **Any crypto-policy change whose result goes beyond the `FIPS` policy.** The desired policy is
  built in a scratch directory with the package's own `build-crypto-policies.py`, without applying
  it, and compared. This refuses `FIPS:TEST-PQ` on AlmaLinux 10.1, and switching to `DEFAULT` or
  `DEFAULT:PQ`. Modules that only remove algorithms, such as `NO-PQ`, are allowed. If the policy
  cannot be built in advance, it is refused rather than guessed at.

These checks also run on your machine when it is in FIPS mode. There the requested key exchange and
key algorithms go to its own ssh client, which can drop them mid-handshake in the same way, and a
crypto-policy change reaches its own sshd (it is often a bastion people log in to). With console
access, `ssh_key_rotation_allow_non_fips_algorithms: true` turns these checks off.

Whether a FIPS-mode host can use PQC for SSH at all depends on the distribution. On AlmaLinux 10.1
it cannot: its `FIPS` policy comments "not supported in FIPS ATM" for OpenSSH. RHEL 10.2 adds the
NIST-curve hybrids `mlkem768nistp256-sha256` and `mlkem1024nistp384-sha384` to OpenSSH and its
`FIPS` policy (while `mlkem768x25519-sha256` stays out), so asking for those on a 10.2 host is
allowed. Upstream OpenSSH (10.2 on Ubuntu 26.04, for example) does not offer them, so your machine
would need an OpenSSH that does.

### FIPS mode is not FIPS validation

`fips_enabled=1` means the system *enforces* FIPS rules. It does not mean the software doing it
holds a FIPS 140-3 certificate, which is what a compliance requirement usually needs.

**AlmaLinux.** Checked against NIST's CMVP lists in October 2026: AlmaLinux 9.2 and 9.6 have FIPS
140-3 validated modules, sponsored by TuxCare. For 9.2 these include the kernel (certificate #5441)
and OpenSSL (#5482), which replaced the original #4750 and #4823; for 9.6, for example, OpenSSL
(#5373). The validated packages come from TuxCare's repository, free for non-commercial use;
commercial use and patching that stays inside the validated boundary need paid TuxCare Enterprise
Support. No AlmaLinux 10.x module is validated, in process or in testing, so an AlmaLinux 10.1 host
in FIPS mode runs packages that are *not* validated. On AlmaLinux 9, the validated builds are
TuxCare's, not the community repositories'. Sources:
[NIST CMVP](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules),
[AlmaLinux FIPS 140-3 certification](https://almalinux.org/security/fips-certification/) (its "9.6
in progress" status is out of date).

**Rocky Linux.** The community repositories do not ship validated builds. CIQ provides FIPS 140-3
validated kernel, OpenSSL, NSS, libgcrypt and GnuTLS modules for Rocky Linux 8 and 9 with its RLC
Pro subscription (NIST lists them under the vendor Ctrl IQ). No Rocky Linux 10 module is validated
yet: "Rocky Linux from CIQ (RLC) 10" modules entered CMVP testing in September 2026. Sources:
[NIST CMVP modules in testing](https://csrc.nist.gov/projects/cryptographic-module-validation-program/modules-in-process/iut-list),
[CIQ on FIPS 140-3 for Rocky Linux](https://www.prnewswire.com/news-releases/ciq-announces-fips-140-3-compliance-for-rocky-linux-empowering-secure-open-source-adoption-302437642.html).

So the install step **stops** on any AlmaLinux or Rocky Linux host in FIPS mode and explains the
gap. It cannot tell vendor-validated builds from community ones. If the host runs TuxCare's or
CIQ's validated packages, or you accept the gap, set
`ssh_key_rotation_accept_fips_validation_gap: true`.

## Policies that cut clients off

Before any crypto-policy change on a host, FIPS mode or not, the role builds the desired policy
without applying it and asks:

- **Could this playbook still connect?** The key exchange, host key and cipher lists must each
  share at least one algorithm with what your machine's ssh would really offer: its settings as
  `ssh -G` shows them, which include its config files, its own crypto policy and the options Ansible
  passes. The old and new keys must also still be accepted. If `ssh -G` cannot be run, the check
  falls back to what ssh was built with (`ssh -Q`), with a warning. If not, the run stops, with no override: the change
  would cut off the run's own connection. Run from a machine whose OpenSSH supports the new policy.
- **Would only post-quantum key exchange be left?** As under RHEL 10.2's `FUTURE`, that cuts off
  every client without PQC. The run stops; if every client that needs the host supports PQC, set
  `ssh_key_rotation_allow_pqc_only_kex: true`.

If the policy cannot be built in advance on a host that is not in FIPS mode, these checks are
skipped with a warning. Local modules under `/etc/crypto-policies/policies/modules/` are included.

## Troubleshooting

**The install step says `sshd -T` does not list an algorithm, or the verify step's probe fails.**
Work through these in order:

1. Your machine's ssh supports it: `ssh -Q kex`, `ssh -Q key-sig`.
2. The host's sshd supports it: `sudo sshd -T | grep -i kexalgorithms`.
3. On RHEL-family hosts, the crypto policy allows it: `update-crypto-policies --show`. Algorithms
   usually have to come from the policy; see [How it works](#how-it-works).
4. No other file in `/etc/ssh/sshd_config.d/` (such as `40-redhat-crypto-policies.conf` or
   `50-redhat.conf`) overrides it.
5. The host is not in FIPS mode: `cat /proc/sys/crypto/fips_enabled`. See
   [FIPS-mode hosts](#fips-mode-hosts).

**"Desired crypto policy ... needs module(s) ..., not found under ...".** The policy names a module
(the part after `:`) that the host, or your own machine, does not have. Nothing was changed. List what exists:

```bash
ls /usr/share/crypto-policies/policies/modules/ /etc/crypto-policies/policies/modules/
```

Check for a typo, or add your own `MODULE.pmod` under `/etc/crypto-policies/policies/modules/`.
EL10 has no `PQ` module; see [Crypto-policy modules](#crypto-policy-modules).
