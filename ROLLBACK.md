# Rollback Procedure — Hybrid GPU Boot Fix

## Backup location

The installer (`apply-gpu-hybrid-fix.sh`) creates a timestamped,
root-only backup directory at the moment it runs:

```
/root/gpu-hybrid-fix-<YYYYMMDD-HHMMSS>/
```

Based on the installed files' timestamps, the installer ran at
**2026-07-15 02:53:43** (WITA), so the directory is very likely:

```
/root/gpu-hybrid-fix-20260715-0253XX/
```

**Confirm the exact name** (this document intentionally does not assert
an unverified exact value — the archive was built without root access to
`/root`):

```sh
sudo ls -la /root/ | grep gpu-hybrid-fix
```

That directory contains, per the installer's own design:

```
etc/environment                  # exact pre-fix copy, mode/owner/timestamps preserved (cp -a)
environment.sha256.before        # checksum of /etc/environment before the fix
environment.sha256.after         # checksum of /etc/environment after the fix
environment.stat.before          # full `stat` output before
environment.stat.after           # full `stat` output after
ROLLBACK.sh                      # self-contained rollback script (see below)
MANIFEST.txt                     # summary of every change made
```

A copy of the pre-fix `/etc/environment` content is also preserved in
this archive at `backups/environment.before`, independent of the
`/root` backup, in case that directory is ever lost.

## Rollback procedure

The installer already wrote a ready-to-run rollback script into the
backup directory. To reverse every change:

```sh
sudo sh /root/gpu-hybrid-fix-<timestamp>/ROLLBACK.sh
```

This performs, in order:

1. Restores `/etc/environment` from the preserved backup (`install -m 644
   -o root -g root`, same permissions as the original).
2. Disables and stops `gpu-mode-detect.service`
   (`systemctl disable --now`).
3. Removes `/etc/systemd/system/gpu-mode-detect.service` and runs
   `systemctl daemon-reload`.
4. Removes `/usr/local/bin/detect-gpu-mode.sh` and
   `/usr/local/bin/nvidia-offload`.
5. Removes the runtime-generated `/run/environment.d/90-gpu-mode.conf`
   (this file is tmpfs and would disappear on its own on the next reboot
   regardless).

You must log out (or reboot) after running this for the restored
`/etc/environment` to take effect in a fresh session, since PAM only
re-reads it at session start.

## Files restored by rollback

| File | Action |
|---|---|
| `/etc/environment` | Restored to exact pre-fix content (the four NVIDIA-only variables come back) |

## Service removal (performed by rollback)

| Unit | Action |
|---|---|
| `gpu-mode-detect.service` | Disabled, stopped, unit file deleted, `daemon-reload` run |

## Uninstall steps (manual, if you want to remove the fix without the
automated script — equivalent to running `ROLLBACK.sh` by hand)

```sh
sudo install -m 644 -o root -g root /root/gpu-hybrid-fix-<timestamp>/etc/environment /etc/environment
sudo systemctl disable --now gpu-mode-detect.service
sudo rm -f /etc/systemd/system/gpu-mode-detect.service
sudo systemctl daemon-reload
sudo rm -f /usr/local/bin/detect-gpu-mode.sh
sudo rm -f /usr/local/bin/nvidia-offload
sudo rm -f /run/environment.d/90-gpu-mode.conf
```

No packages were installed or removed by this fix (`shellcheck` was
installed separately, for linting the detection script during
development — it is not a runtime dependency of anything installed here
and does not need to be removed for a rollback). No initramfs
regeneration, kernel parameter changes, or mkinitcpio changes were made,
so none need to be reverted.

## Important: do not delete backups prematurely

Per the original implementation instructions, **do not delete
`/root/gpu-hybrid-fix-<timestamp>/`** until you are fully satisfied the
Hybrid-mode fix is stable long-term (e.g. after normal daily use across
several reboots in both BIOS modes). This archive
(`~/Backup/hybrid-gpu/`) is a separate, independent copy of the key
artifacts and documentation, but the `/root` backup is the one with the
byte-exact `cp -a` copy (including original timestamps) and should be
kept until you're confident you no longer need to roll back.
