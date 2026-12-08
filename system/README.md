# System Configuration References

This directory holds **reference copies** of system-level configuration files
that require root/sudo privileges to install (i.e. files that live under `/etc`
and are therefore not managed by GNU Stow).

## Contents

_No files currently._ The notes below record hand-made `/etc` changes.

### unbound trust anchor

Pi-hole on this machine uses unbound (`127.0.0.1:5335`) as its recursive
upstream. unbound is chrooted to `/etc/unbound`, so `trust-anchor-file` must
point at `/etc/unbound/trusted-key.key` — `/etc/trusted-key.key` (owned by
`dnssec-anchors`) is outside the chroot and unbound refuses to start with it.

A stale copy makes unbound SERVFAIL on every query after a root KSK rollover
(this happened after KSK-2024 took over in October 2026). The `unbound`
package's own `unbound-trusted-key.hook` keeps the copy in sync, but only
fires when `/etc/trusted-key.key` changes. A copy left behind by an earlier
unbound install/removal therefore survives a reinstall. If unbound starts
returning SERVFAIL for everything, check this first:
`dig +cd @127.0.0.1 -p 5335 example.org` succeeding means DNSSEC validation is
the problem; fix with `sudo cp /etc/trusted-key.key /etc/unbound/` and
restart unbound.

Relatedly, `/etc/systemd/resolved.conf.d/no-stub.conf` (`DNSStubListener=no`)
is required: pihole-FTL binds `0.0.0.0:53`, which conflicts with resolved's
stub listener on `127.0.0.53:53`.

The machine runs on AMD graphics (`amdgpu`), which needs no special modprobe
configuration — early KMS is handled by `MODULES=(amdgpu)` in
`/etc/mkinitcpio.conf`, and CPU microcode is bundled automatically by the
`microcode` mkinitcpio hook (`amd-ucode`).

## Notes

- Files here are **not** automatically installed by `stow.sh` — they require
  manual installation with sudo.
- Always review system config files before copying them into `/etc/`.
- Keep these updated when you make system-level changes.
