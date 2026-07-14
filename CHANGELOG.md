# Changelog — Hybrid GPU Boot Fix (2026-07-15)

Chronological record of the day's work, reconstructed from journal
timestamps, file timestamps, and the conversation itself.

## Timeline

**2026-07-15, ~01:42–01:48** — Four failed boot attempts in BIOS
Hybrid/Dynamic mode, each lasting roughly one minute before being
manually rebooted. All four were later found (via the persistent
systemd journal) to share an identical crash signature.

**2026-07-15, 01:49:46** — BIOS reverted to Discrete mode; machine
booted normally and was usable again.

**Read-only audit.** A full, read-only investigation was performed
covering kernel parameters, NVIDIA configuration, Intel iGPU support,
PRIME configuration, DRM/KMS, mkinitcpio, modprobe.d, initramfs modules,
environment variables, SDDM configuration, niri configuration, XDG
session setup, the Vulkan/OpenGL/libva stack, firmware, systemd services,
udev rules, and package versions. No single static-configuration finding
was conclusive on its own.

**Confirmed hypothesis (not a failed one — proven directly).** The
persistent journal from the four failed boots was still available
(`journalctl -b -N`). All four showed the identical sequence: the Intel
iGPU (`i915`) loading cleanly and becoming the primary framebuffer
device, NVIDIA correctly reporting no display output
(`Cannot find any crtc or sizes`), and the SDDM greeter's Qt6 process
crashing with `SIGABRT` while trying to create a GLX context
(`QGLXContext: Failed to create dummy context` →
`Failed to create RHI (backend 2)`). Root cause: `/etc/environment`
unconditionally forced NVIDIA-only GPU vendor-selection variables
(`GBM_BACKEND=nvidia-drm`, `__GLX_VENDOR_LIBRARY_NAME=nvidia`,
`LIBVA_DRIVER_NAME=nvidia`, `NVD_BACKEND=direct`) into every PAM session,
including the greeter, via `pam_env.so`. Full detail in `ROOT_CAUSE.md`.

**Architecture design.** A long-term, best-practice architecture was
designed rather than a minimal patch: remove the three variables that
were never actually necessary (relying on `libglvnd`/`libva`
auto-detection), and replace the one genuinely load-bearing variable
(`GBM_BACKEND`, needed only because GBM has no vendor-neutral dispatch
layer) with a boot-time detection service that sets it conditionally
based on which GPU is actually primary. A `nvidia-offload` PRIME
render-offload wrapper was added as the correct long-term home for
per-application NVIDIA forcing. Full detail in `IMPLEMENTATION.md`.

**Safety mechanism built first.** A single idempotent installer script
(`apply-gpu-hybrid-fix.sh`) was written to: back up `/etc/environment`
with `cp -a` (preserving mode/owner/timestamps) and a SHA-256 checksum,
verify the backup before touching the original, install all new files,
enable and run the detection service once, and write a self-contained
`ROLLBACK.sh` and `MANIFEST.txt` into the backup directory. Nothing was
applied to the system at this stage — everything was staged first.

**Mechanism verification before applying anything.** Before running the
installer, the claim that `/run/environment.d` is actually consumed by
the relevant processes was explicitly verified rather than assumed —
checked against the `environment.d(5)` man page's APPLICABILITY section,
the actual `systemd-environment-d-generator` binary's embedded search
paths, and the real PAM configuration files (`/etc/pam.d/sddm-greeter`,
`/etc/pam.d/system-login`). Conclusion: SDDM's greeter does **not**
consume `/run/environment.d` (it's a directly-exec'd process, not a
`systemd --user` unit) — which is fine, since it never needed
`GBM_BACKEND` anyway. niri **does** consume it correctly, since it's
started via `systemctl --user start niri.service`. No redesign was
needed, but the mechanism was proven, not assumed.

**Detection-logic design review — initial approach superseded.** The
first working version of `detect-gpu-mode.sh` used
`lspci -k | grep "Kernel driver in use: i915"`. Before installing
anything, this was explicitly reviewed against six alternatives
(`/sys/class/drm`, DRM connector status, framebuffer ownership, primary
DRM device / `boot_vga`, udev, PCI vendor/class presence). The `lspci`
approach was rejected — `pciutils`' own documentation disclaims default
output stability for scripting, and hardcoding the driver name "i915" is
fragile against Intel's ongoing `i915` → `xe` driver transition (this
exact hardware already lists `xe` as an available alternative module).
**`boot_vga` was selected** as objectively superior: verified empirically
in both BIOS modes, driver-name-agnostic, and — uniquely — correctly
generalizes to hardware-MUX laptop designs as well as this laptop's
mux-less design. Full comparison in `DETECTION.md`.

**Detection logic rewritten and verified.** `detect-gpu-mode.sh` was
updated to use `boot_vga` + PCI vendor ID, with a PCI class/vendor
presence fallback for the rare case `boot_vga` is unpopulated. Verified
clean with `bash -n` and `shellcheck -S error` (also clean at
shellcheck's full default severity). No other file in the design was
changed during this step.

**2026-07-15, 02:53:43** — Installer applied to the live system
(confirmed via installed-file timestamps): `/etc/environment` cleaned
up, `/usr/local/bin/detect-gpu-mode.sh`, `/usr/local/bin/nvidia-offload`,
and `/etc/systemd/system/gpu-mode-detect.service` installed and enabled.

**2026-07-15, ~02:55:38** — Intermediate Discrete-mode boot ended (used
to apply the installer).

**2026-07-15, 02:56:14** — Machine rebooted with the BIOS GPU mode
switched to **Hybrid/Dynamic**.

**2026-07-15, 02:56:21** — `gpu-mode-detect.service` ran automatically
and correctly detected `hybrid` mode (Intel iGPU holds `boot_vga`).

**2026-07-15, 02:56:22–02:56:28** — SDDM greeter started, rendered, and
accepted login successfully — no crash, unlike all four previous
Hybrid-mode attempts.

**2026-07-15, 02:56:30** — `niri.service` started and has remained
stable since (confirmed running 20+ minutes later during archive
creation).

**2026-07-15, ~03:13–03:25** — This archive was created. While building
it, the fully successful Hybrid-mode boot was discovered and
independently verified live: no crash signature in the current boot's
journal, correct `boot_vga` detection, niri running with no
`GBM_BACKEND` in its environment (correct for Hybrid mode), default
`glxinfo -B` correctly rendering via Intel, and
`nvidia-offload glxinfo -B` correctly rendering via NVIDIA. Full evidence
in `VALIDATION.md`.

## Summary: hypothesis vs confirmation

| Item | Status |
|---|---|
| Root cause (env var forcing crashes SDDM greeter) | Formed from static-config reasoning during the audit, then **confirmed directly** by identical journal evidence across all four failed boots — not a failed hypothesis, the first strong candidate held up |
| `lspci`-based GPU-mode detection | Implemented first, then **superseded** after explicit design review found `boot_vga` objectively superior on every evaluated axis |
| Architectural fix (env var cleanup + conditional `GBM_BACKEND` + PRIME wrapper) | Designed, safety-backed, staged, verified, installed, and **confirmed working** via a real Hybrid-mode boot |
| Discrete-mode non-regression | Not yet re-tested after the fix (would require another BIOS switch + reboot) — flagged explicitly in `VALIDATION.md` as the one remaining open item |

## 2026-07-15 — Documentation pass 2: lessons learned, reproducibility, and consistency review

No system configuration, installed files, or services were touched during
this pass — documentation only, performed entirely within
`~/Backup/hybrid-gpu/`.

- **Added `LESSONS_LEARNED.md`** — a distilled, retrospective synthesis
  (executive summary, root cause, why the original configuration failed,
  why global GPU vendor overrides are dangerous in general, why the final
  architecture is more robust, why `boot_vga` was selected over every
  rejected alternative, general transferable lessons, and what would be
  done differently starting from scratch). Written to stand alone from
  the rest of the archive, cross-referencing `ROOT_CAUSE.md` and
  `DETECTION.md` for full technical detail rather than repeating it.
- **Expanded `README.md`** with two new sections:
  - **"Reproducing This Fix On Another Machine"** — a self-contained
    practical workflow (prerequisites, diagnosis checklist, verification
    steps, file-by-file implementation reference, per-mode validation
    expectations, PRIME offload expectation, rollback summary) for
    applying this same fix to a different Intel/NVIDIA Hybrid laptop or
    after a full reinstall of this one.
  - **"Future Improvements"** — AMD hybrid support, detection
    improvements for hardware-MUX laptops, `xe` driver support, desktop
    environment compatibility beyond niri, packaging as an installable
    utility, a systemd-generator-based alternative implementation, and
    multi-GPU laptop support — none of these have been implemented, they
    are recorded as open ideas.
  - The "Where to look next" index table was updated to include
    `LESSONS_LEARNED.md`.
- **Consistency review across all documents**: checked for duplicated
  content, inconsistent terminology, and missing cross-references.
  Trimmed one genuine duplication (the full `glxinfo -B` output blocks
  were repeated verbatim in both `IMPLEMENTATION.md` and `VALIDATION.md`;
  `IMPLEMENTATION.md` now summarizes the result and points to
  `VALIDATION.md` for the full evidence). No technical conclusions were
  changed by this pass — only presentation, organization, and
  cross-referencing.

## 2026-07-15 — Documentation pass 3: actionable step-by-step procedure

Gap identified: the "Reproducing This Fix On Another Machine" section
added in pass 2 described *what* belongs where (a reference table) but
never gave an actual runnable, ordered procedure — notably, it never
stated the manual "reboot, enter BIOS, switch GPU mode" step at all,
without which the rest of the section can't actually be followed
end-to-end.

- **`README.md` "Implementation" subsection rewritten** as a numbered,
  copy-pasteable procedure: (1) back up `/etc/environment` with checksum,
  (2) install the two helper scripts and the service unit via
  `install -m`, (3) edit `/etc/environment` to remove the hardcoded GPU
  variables, (4) enable the service and do a safe dry run
  (`systemctl start` + inspect the generated
  `/run/environment.d/90-gpu-mode.conf` — read-only PCI inspection plus a
  tmpfs write only, does not affect the running session), (5) **reboot,
  enter BIOS/UEFI, and switch the GPU mode setting — explicitly called
  out as a manual, unscriptable firmware step**, (6) log back in and run
  the existing "Validation" section's commands to confirm. The previous
  file-location reference table was kept, retitled "Reference — where
  each file belongs," directly below the new steps.
- No technical conclusion changed — this closes a procedural gap (steps
  were implied but never written down), not a factual one.
