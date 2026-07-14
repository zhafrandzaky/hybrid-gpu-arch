# Root Cause Analysis — Hybrid GPU Boot Failure

> For a shorter, retrospective synthesis of this document (executive
> summary, general lessons, what to do differently next time), see
> `LESSONS_LEARNED.md`.

## Original problem

Switching the BIOS GPU mode from **Discrete** (dGPU only) to
**Hybrid/Dynamic**:

- GRUB/systemd-boot appeared normally, Arch started booting.
- The screen went **permanently black** before reaching the desktop.
- Reverting BIOS back to Discrete made the machine usable again
  immediately, with no other changes.

Known configuration at the time:

- Kernel command line: `initrd=\intel-ucode.img
  initrd=\initramfs-linux-lts.img root=PARTUUID=2e29f5d4-80da-4558-a691-d2e26e7c4810
  rootflags=subvol=@ rw nvidia-drm.modeset=1 quiet loglevel=3`
- `mkinitcpio.conf`: `MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)`,
  `HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole
  block filesystems fsck)` — no i915 blacklist.
- `/etc/environment`:
  ```
  LIBVA_DRIVER_NAME=nvidia
  GBM_BACKEND=nvidia-drm
  __GLX_VENDOR_LIBRARY_NAME=nvidia
  NVD_BACKEND=direct
  ```

## Investigation timeline

1. **Read-only audit** of kernel parameters, NVIDIA config, Intel iGPU
   support, PRIME config, DRM/KMS config, mkinitcpio, modprobe.d, udev
   rules, package versions, SDDM/niri configuration, and environment
   variables. No obvious single misconfiguration jumped out from static
   inspection alone (i915 had no blacklist, mkinitcpio modules were
   correct, NVIDIA DKMS was built against the running kernel).

2. **Key move: checking the persisted systemd journal for the failed
   boots.** Four short-lived boots (each ~1 minute of uptime, ending in a
   clean `SIGTERM`/shutdown rather than a hang) immediately preceded the
   final revert-to-Discrete boot. These were the four failed Hybrid-mode
   attempts, and — because the journal is persistent — their full boot
   logs were still recoverable with `journalctl -b -N`.

3. **Identical crash signature on all four failed boots.** This ruled out
   a race condition or flaky hardware and confirmed a deterministic
   software misconfiguration.

## Root cause

In Hybrid BIOS mode, the internal display panel is wired to the **Intel
iGPU**, not the NVIDIA GPU. Kernel evidence from the failed boots:

```
nvidia-modeset: WARNING: GPU:0: Unable to read EDID for display device DP-2
nvidia 0000:01:00.0: [drm] Cannot find any crtc or sizes
...
i915 0000:00:02.0: [drm] Found alderlake_s/raptorlake_s (device ID a78b) integrated display
...
fbcon: i915drmfb (fb0) is primary device
```

NVIDIA correctly reports it has **no display output** in this mode (this
is expected, harmless Optimus/hybrid behavior — NVIDIA is offload-only
when the iGPU drives the panel). The Intel iGPU driver (`i915`) loads
without any errors and becomes the primary framebuffer device.

The problem was **`/etc/environment`**, parsed by `pam_env` into every PAM
session including the SDDM greeter and the user's login session. It
unconditionally set:

```
LIBVA_DRIVER_NAME=nvidia
GBM_BACKEND=nvidia-drm
__GLX_VENDOR_LIBRARY_NAME=nvidia
NVD_BACKEND=direct
```

These four variables force every GL/EGL/GLX/GBM/VA-API client on the
system to use the NVIDIA vendor stack, unconditionally, regardless of
which GPU is actually driving the display. This is correct **only** when
NVIDIA is the sole KMS/display-owning GPU (BIOS Discrete mode) — which is
exactly why Discrete mode always worked. In Hybrid mode it is actively
wrong.

## Why SDDM crashed

SDDM's greeter runs on Xorg (`/etc/sddm.conf.d/99-inir-theme.conf` sets
`DisplayServer=x11`, from the `ii-pixel` greeter theme). The greeter's PAM
service, `/etc/pam.d/sddm-greeter`, explicitly loads `/etc/environment`:

```
auth  required  pam_env.so   # Load environment from /etc/environment and ~/.pam_environment
```

So the greeter process (`sddm-greeter-qt6`) started with
`__GLX_VENDOR_LIBRARY_NAME=nvidia` forced into its environment. It then
tried to create an OpenGL context via GLX, identically on all four failed
boots:

```
sddm-greeter-qt6[...]: QGLXContext: Failed to create dummy context
sddm-greeter-qt6[...]: Adding view for "eDP-2" QRect(0,0 1920x1080)
sddm-greeter-qt6[...]: QRhiGles2: Failed to create temporary context
sddm-greeter-qt6[...]: QRhiGles2: Failed to create context
sddm-greeter-qt6[...]: Failed to create RHI (backend 2)
sddm-greeter-qt6[...]: Failed to initialize graphics backend for OpenGL.
systemd-coredump[...]: Process ... (sddm-greeter-qt) ... terminated abnormally with signal 6/ABRT
```

The greeter forced its GLX client to use the NVIDIA vendor library, but
the X server it was talking to was running against the iGPU (the only
GPU with an actual display output in this mode) — so no usable NVIDIA GLX
surface existed. Context creation failed, Qt's RHI (rendering hardware
interface) had no backend to fall back to, and the greeter process
aborted (`SIGABRT`). Nothing was ever drawn to the screen: the permanent
black screen occurred **before niri or any user session even started**.

This happened identically across all four captured boot attempts —
deterministic, not a race condition.

## Why the old `/etc/environment` was incorrect

- `__GLX_VENDOR_LIBRARY_NAME=nvidia` and `LIBVA_DRIVER_NAME=nvidia` were
  never actually necessary, in either BIOS mode. `libglvnd` (which
  provides GLX/EGL vendor dispatch) and `libva` both auto-select the
  correct vendor per GPU device on their own. Forcing them was, at best,
  redundant in Discrete mode, and actively broke Hybrid mode.
- `NVD_BACKEND=direct` only has any effect when `LIBVA_DRIVER_NAME=nvidia`
  is active, so it was dead weight once that was removed.
- `GBM_BACKEND=nvidia-drm` is different: **GBM has no vendor-neutral
  dispatch layer** the way GLX/EGL do via `libglvnd`. Mesa's default GBM
  backend cannot talk to NVIDIA's KMS implementation at all, so this
  variable is genuinely required whenever NVIDIA is the sole display GPU
  (Discrete mode) — which is exactly why niri worked in Discrete mode in
  the first place. It must be **absent** when a different GPU
  (Intel iGPU) is driving the panel, or mesa's GBM backend would be
  bypassed/mismatched against the wrong KMS device.

## Why the new architecture fixes it

- The three variables that were never actually necessary
  (`__GLX_VENDOR_LIBRARY_NAME`, `LIBVA_DRIVER_NAME`, `NVD_BACKEND`) were
  removed from `/etc/environment` entirely, with no replacement — relying
  on `libglvnd`/`libva`'s built-in per-device auto-selection, which is
  correct in both BIOS modes.
- `GBM_BACKEND` — the one variable that is genuinely load-bearing in
  Discrete mode and genuinely wrong in Hybrid mode — is no longer
  hardcoded anywhere. It is now set **conditionally, at every boot**, by
  a new `gpu-mode-detect.service`, based on which GPU the firmware itself
  flagged as the primary display device (`boot_vga`). See
  `IMPLEMENTATION.md` and `DETECTION.md` for the full mechanism.
- Because detection happens automatically at boot regardless of which
  BIOS mode is currently selected, the fix is not tied to "Hybrid" or
  "Discrete" specifically — it is correct in whichever mode the firmware
  is set to, including if the BIOS mode is switched again in the future.
- For on-demand use of the NVIDIA GPU regardless of mode, the
  `nvidia-offload` PRIME render-offload wrapper provides the
  `__GLX_VENDOR_LIBRARY_NAME=nvidia` / `__NV_PRIME_RENDER_OFFLOAD=1`
  variables **per-invocation** instead of globally — the correct
  long-term home for those variables.

This has since been confirmed empirically: see `VALIDATION.md` for real
Hybrid-mode boot logs showing no crash, a successful SDDM login, and a
running niri session with the correct GPU rendering by default.
