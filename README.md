# Hybrid GPU Configuration — Lenovo LOQ (Arch Linux)

**Status as of 2026-07-15: Fix implemented and validated. Hybrid BIOS mode boots successfully.**

This archive documents the investigation, root-cause analysis, architecture
design, implementation, and validation of a BIOS Hybrid/Dynamic GPU-mode
boot failure on this laptop, performed on 2026-07-15. It is intended to be
a complete, self-contained record — readable and actionable years later,
without access to the original conversation.

## Overview

Switching the BIOS GPU mode from **Discrete** (NVIDIA-only) to
**Hybrid/Dynamic** (Intel iGPU + NVIDIA dGPU) caused a permanent black
screen at boot: GRUB/systemd-boot and the kernel booted normally, but the
screen went black before reaching the login screen. Discrete mode always
worked. Investigation (see `ROOT_CAUSE.md`) found the cause in
`/etc/environment`: four NVIDIA-only GPU vendor-selection variables were
hardcoded system-wide, which is only correct when NVIDIA is the sole
display GPU. In Hybrid mode the Intel iGPU drives the internal panel
instead, and those forced variables crashed the SDDM greeter outright.

The fix (see `IMPLEMENTATION.md`) removes the hardcoded variables and
replaces the one that is still genuinely needed (`GBM_BACKEND`) with a
boot-time detection service that sets it conditionally, based on which
GPU the firmware actually flagged as primary. The detection method itself
went through an explicit design review (see `DETECTION.md`) before
implementation.

The fix has been installed and **the machine has since been rebooted into
Hybrid BIOS mode and confirmed working** — see `VALIDATION.md` for the
full evidence (journal excerpts, `glxinfo` output on both the default and
offloaded rendering paths, service status).

## Current GPU architecture

| Component | Value |
|---|---|
| Laptop | Lenovo LOQ |
| iGPU | Intel Raptor Lake-S UHD Graphics (PCI `0000:00:02.0`, vendor `0x8086`, device `0xa78b`), driver `i915` (kernel also ships `xe` as an alternative module for this device class) |
| dGPU | NVIDIA GeForce RTX 4050 Laptop GPU / AD107M (PCI `0000:01:00.0`, vendor `0x10de`), driver `nvidia` (NVIDIA Open DKMS) |
| NVIDIA driver | `nvidia-open-dkms` 610.43.02, built against the running kernel via DKMS |
| Kernel | Linux 6.18.36-1-lts |
| Distro | Arch Linux |
| Compositor | Niri (Wayland) 26.04-1 |
| Display manager | SDDM 0.21.0-7, Xorg-based greeter (`ii-pixel` theme forces `DisplayServer=x11`) |
| Mux design | Mux-less (Advanced Optimus style): in BIOS Discrete mode the iGPU disappears from the PCI bus entirely; in Hybrid mode both GPUs are enumerated and the iGPU drives the internal panel |

## BIOS mode

Two BIOS GPU-mode settings exist and are switched manually in firmware
setup (not from the OS):

- **Discrete** — NVIDIA is the only GPU on the PCI bus. The Intel iGPU is
  completely absent (confirmed via `lspci`). Always booted successfully,
  even before this fix.
- **Hybrid/Dynamic** — both GPUs are enumerated. The Intel iGPU drives the
  internal panel (`eDP-2`) as the primary display device; NVIDIA is
  present but has no display output of its own (`nvidia 0000:01:00.0:
  [drm] Cannot find any crtc or sizes` — expected and harmless). This mode
  previously caused a permanent black screen; it now boots successfully.

## Discrete-mode workflow (NVIDIA-only)

No special action is required. `gpu-mode-detect.service` detects that
NVIDIA holds `boot_vga` and writes `GBM_BACKEND=nvidia-drm` into
`/run/environment.d/90-gpu-mode.conf`, which niri needs because NVIDIA's
KMS implementation is not compatible with mesa's default GBM backend.
Rendering, the SDDM greeter, and niri all run directly on NVIDIA.

## Hybrid-mode workflow (Intel iGPU primary, NVIDIA on demand)

No special action is required either. On boot, `gpu-mode-detect.service`
detects that the Intel iGPU holds `boot_vga` and leaves `GBM_BACKEND`
unset, so niri uses mesa's default GBM backend against the iGPU. Default
rendering (SDDM greeter, niri, ordinary applications) runs on the Intel
iGPU. To run a specific application on the NVIDIA GPU instead (games,
GPU-compute, anything wanting the dGPU), prefix the command:

```sh
nvidia-offload <command>
# e.g.
nvidia-offload glxinfo -B
nvidia-offload steam
```

This is confirmed working — see `VALIDATION.md` for the actual
`glxinfo -B` output on both paths, captured live on this machine after a
real Hybrid-mode boot.

## Reproducing This Fix On Another Machine

This section is a self-contained workflow for applying the same fix to a
different Intel/NVIDIA Hybrid laptop, or after a full reinstall of this
one. It summarizes the relevant parts of `ROOT_CAUSE.md`,
`IMPLEMENTATION.md`, `DETECTION.md`, `VALIDATION.md`, and `ROLLBACK.md` —
see those documents for full technical detail and evidence; this section
is the practical checklist.

### Prerequisites

- Arch Linux (or an Arch-based distribution using the same package names)
- NVIDIA Open DKMS (`nvidia-open-dkms`) or the proprietary NVIDIA driver
  — the same class of problem applies to either, since both provide the
  `nvidia_drm`/`nvidia-drm` GBM backend this fix accounts for
- An Intel iGPU alongside the NVIDIA GPU (the fix is written for
  Intel+NVIDIA specifically; see `Future Improvements` below for AMD)
- Niri, or another `systemd --user`-managed Wayland compositor
  (wlroots/smithay-based compositors share the same GBM-backend
  requirement — see `ROOT_CAUSE.md`)
- SDDM as the display manager
- A Wayland session (the greeter itself may run on Xorg, as it does on
  this machine — that is independent of the fix)

### Diagnosis checklist

Confirm the symptom matches before assuming the same fix applies:

- **Symptoms**: boots and logs in normally in one BIOS GPU mode
  (typically "Discrete" / dGPU-only), but produces a permanent black
  screen before the login screen in the other mode ("Hybrid" /
  "Dynamic" / "Optimus"), with no visible error.
- **`journalctl --list-boots`** — look for short-lived boots (roughly a
  minute of uptime) immediately before a revert back to the working BIOS
  mode. These are very likely the failed attempts, and — because the
  journal is persistent — their logs usually survive the revert.
- **`journalctl -b -N`** (where `-N` is one of the short boot indices
  found above) — search for the crash signature documented in
  `ROOT_CAUSE.md`: `Cannot find any crtc or sizes` from the NVIDIA
  driver, followed by `QGLXContext: Failed to create dummy context` /
  `Failed to create RHI` / `SIGABRT` from the SDDM greeter.
- **`glxinfo -B`** (needs `mesa-utils`) — run in the currently-working
  BIOS mode to see which GPU renders by default today.
- **Environment inspection** — `cat /etc/environment` and
  `systemctl --user show-environment`: look specifically for
  `GBM_BACKEND`, `__GLX_VENDOR_LIBRARY_NAME`, `LIBVA_DRIVER_NAME`, or
  `NVD_BACKEND` set unconditionally, system-wide.
- **SDDM verification** — check which greeter backend is configured
  (`grep DisplayServer /etc/sddm.conf.d/*.conf` or `/etc/sddm.conf`) and
  confirm its PAM service loads `/etc/environment`
  (`grep pam_env /etc/pam.d/sddm* `).

### Verification steps

**Confirm the root cause before changing anything.** Do not apply this
fix speculatively — reproduce the evidence first:

1. Find the exact crash signature in the failed boot's journal (above).
   If it's absent, this is a different problem.
2. Confirm which GPU is flagged primary in each BIOS mode:
   `for d in /sys/bus/pci/devices/*/; do echo "$d $(cat "$d/boot_vga" 2>/dev/null) $(cat "$d/vendor" 2>/dev/null)"; done`
   — the device with `boot_vga = 1` is the one actually driving the
   display.
3. Confirm the offending variables are in `/etc/environment` (not some
   other file) and are loaded via `pam_env.so` into the greeter's PAM
   service specifically (`/etc/pam.d/sddm-greeter` on this system) — see
   `ROOT_CAUSE.md` for why this matters.

### Implementation

**Step-by-step — commands to actually run, in order.** The exact file
contents to install in steps 2 and 3 are preserved verbatim in this
archive's `installed-files/` (copy from there if reproducing on this same
machine after a reinstall) or in `IMPLEMENTATION.md` (if setting this up
on different hardware — read it first and adjust for that machine's own
PCI IDs/paths where relevant).

1. **Back up `/etc/environment` before touching it**, preserving mode,
   owner, and timestamps:
   ```sh
   BACKUP=/root/gpu-hybrid-fix-backup-$(date +%Y%m%d-%H%M%S)
   sudo mkdir -p "$BACKUP"
   sudo cp -a /etc/environment "$BACKUP/environment"
   sha256sum /etc/environment | sudo tee "$BACKUP/environment.sha256"
   ```
2. **Install the helper scripts and the service unit**:
   ```sh
   sudo install -m 755 -o root -g root installed-files/detect-gpu-mode.sh /usr/local/bin/detect-gpu-mode.sh
   sudo install -m 755 -o root -g root installed-files/nvidia-offload      /usr/local/bin/nvidia-offload
   sudo install -m 644 -o root -g root installed-files/gpu-mode-detect.service /etc/systemd/system/gpu-mode-detect.service
   ```
3. **Edit `/etc/environment`**: remove `GBM_BACKEND`,
   `__GLX_VENDOR_LIBRARY_NAME`, `LIBVA_DRIVER_NAME`, `NVD_BACKEND` (or any
   equivalent hardcoded GPU vendor variable found during Diagnosis
   above). See `installed-files/environment` in this archive for the
   exact resulting content used on this machine.
4. **Enable the service and do a safe dry run now** (read-only PCI
   inspection plus a write to tmpfs `/run` only — does not touch the
   current session):
   ```sh
   sudo systemctl daemon-reload
   sudo systemctl enable gpu-mode-detect.service
   sudo systemctl start gpu-mode-detect.service
   systemctl status gpu-mode-detect.service --no-pager
   cat /run/environment.d/90-gpu-mode.conf
   ```
   Confirm the detected mode matches the BIOS mode you are currently in
   before proceeding.
5. **Reboot, enter BIOS/UEFI setup, and switch the GPU mode setting**
   (e.g. Discrete → Hybrid/Dynamic, or the reverse) — this is a manual
   firmware change performed before the OS loads and cannot be scripted.
   Save and exit to reboot into the new mode.
6. **Let the machine boot normally and log in.** If it reaches the login
   screen and desktop without a black screen, the fix is working for
   this mode. Then run the commands in **Validation** below to confirm
   the details (correct renderer, correct/absent `GBM_BACKEND`, correct
   service status) rather than relying on "it looks fine."

**Reference — where each file belongs:**

| File | Location | Purpose |
|---|---|---|
| `/etc/environment` | existing file, edited | Remove any hardcoded GPU vendor-selection variables (`GBM_BACKEND`, `__GLX_VENDOR_LIBRARY_NAME`, `LIBVA_DRIVER_NAME`, and any driver-specific VA-API backend variable). Back up first — see step 1 above. |
| `detect-gpu-mode.sh` | `/usr/local/bin/`, mode `0755 root:root` | Detects which GPU holds `boot_vga` and writes `GBM_BACKEND` conditionally to `/run/environment.d/`. See `DETECTION.md` for the full logic. |
| `gpu-mode-detect.service` | `/etc/systemd/system/`, mode `0644 root:root` | systemd oneshot unit that runs the detection script before any login is possible (`Before=systemd-user-sessions.service display-manager.service`). Enable with `systemctl enable gpu-mode-detect.service`. |
| `nvidia-offload` | `/usr/local/bin/`, mode `0755 root:root` | PRIME render-offload wrapper for forcing a single command onto the NVIDIA GPU on demand. |

### Validation

**Hybrid mode** (non-NVIDIA GPU holds `boot_vga`):

- Expected `glxinfo -B`: `OpenGL vendor string` reports the non-NVIDIA
  GPU (e.g. `Intel`), `OpenGL renderer string` names its Mesa driver.
- Expected environment: `systemctl --user show-environment` shows **no**
  `GBM_BACKEND` variable at all.
- Expected service status: `systemctl status gpu-mode-detect.service`
  is `active (exited)`, and its log line reports the detected mode as
  `hybrid`.

**Discrete mode** (NVIDIA holds `boot_vga`):

- Expected `glxinfo -B`: `OpenGL vendor string: NVIDIA Corporation`.
- Expected environment: `systemctl --user show-environment` shows
  `GBM_BACKEND=nvidia-drm`.
- Expected service status: same as above, with the detected mode
  reported as `discrete`.

**PRIME Render Offload** — regardless of BIOS mode:

```sh
nvidia-offload glxinfo -B
```

Expected result: `OpenGL vendor string: NVIDIA Corporation`, even when
plain `glxinfo -B` (no wrapper) reports a different GPU as the default
renderer. Real output from both paths, captured on this machine, is in
`VALIDATION.md` and `diagnostics/`.

### Rollback

Full procedure and exact commands in `ROLLBACK.md`. Summary:

1. **Restore `/etc/environment`** from its pre-fix backup
   (`install -m 644 -o root -g root <backup>/etc/environment /etc/environment`).
2. **Disable the service**: `systemctl disable --now gpu-mode-detect.service`.
3. **Remove the service unit**:
   `rm -f /etc/systemd/system/gpu-mode-detect.service && systemctl daemon-reload`.
4. **Remove the helper scripts**:
   `rm -f /usr/local/bin/detect-gpu-mode.sh /usr/local/bin/nvidia-offload`.
5. **Restore the backup**: keep the timestamped backup directory
   (`/root/gpu-hybrid-fix-<timestamp>/` on this machine) until the
   rollback itself has been verified to restore the original working
   state.

## Future Improvements

Ideas for extending this work, not yet implemented:

- **AMD hybrid support** — the detection logic already checks for "any
  non-NVIDIA vendor ID," so it should already work with an AMD iGPU in
  place of Intel; this has not been tested on AMD hardware and should be
  verified before relying on it.
- **Automatic GPU topology detection improvements** — the current
  fallback (PCI class/vendor presence, used only if `boot_vga` is
  unpopulated) does not distinguish hardware-MUX laptop designs the way
  the primary `boot_vga` check does; a future revision could add a
  tertiary check (e.g. correlating active DRM connectors to their owning
  GPU) for that narrower case.
- **Support for the `xe` driver** — the detection logic is already
  driver-name-agnostic and does not need changes for `i915` → `xe`
  migrations, but this has not yet been exercised on hardware actually
  running `xe` in place of `i915`; worth a real test once this laptop's
  iGPU generation gets `xe` support (or on different hardware that
  already defaults to it).
- **Desktop environment compatibility** — this fix's `GBM_BACKEND`
  delivery mechanism (`/run/environment.d` via `systemd-environment-d-generator`)
  works for any `systemd --user`-managed Wayland compositor, not just
  niri; the SDDM-side fix (`/etc/environment` cleanup) is compositor-
  independent entirely. Worth confirming explicitly on GNOME/KDE/other
  wlroots-based setups.
- **Packaging as an installable utility** — `detect-gpu-mode.sh`,
  `nvidia-offload`, and `gpu-mode-detect.service` could be packaged as a
  small AUR package for reuse across machines instead of being installed
  by a one-off script.
- **systemd generator alternative** — instead of a oneshot service
  writing to `/run/environment.d`, this could be implemented as a proper
  systemd generator (`systemd.generator(7)`), which would run even
  earlier in boot and avoid depending on unit ordering
  (`Before=systemd-user-sessions.service`) for correctness.
- **Multi-GPU laptops** (more than two GPUs, or two dGPUs) — not
  considered by this design at all; the detection logic assumes exactly
  one "primary" and treats every other enumerated GPU as equivalent,
  which would need revisiting on such hardware.

## Where to look next

| Question | Document |
|---|---|
| What broke, and why exactly? | `ROOT_CAUSE.md` |
| What are the general, transferable lessons? | `LESSONS_LEARNED.md` |
| What changed on the system, file by file? | `IMPLEMENTATION.md` |
| What proof exists that it actually works? | `VALIDATION.md` |
| How do I undo all of this? | `ROLLBACK.md` |
| Why boot_vga and not lspci/DRM/etc.? | `DETECTION.md` |
| What was actually asked for, in order? | `PROMPTS.md` |
| Copies of the files as installed today | `installed-files/` |
| Before/after `/etc/environment` and diff | `backups/` |
| Raw command output captured during validation | `diagnostics/` |
| Chronological log of the whole day | `CHANGELOG.md` |
