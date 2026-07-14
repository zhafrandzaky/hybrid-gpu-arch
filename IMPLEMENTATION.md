# Implementation — Hybrid GPU Boot Fix

This documents every change installed on the system on 2026-07-15. All
files referenced here are also copied verbatim into `installed-files/`
(current live copies, with checksums) and the pre-change state of the one
modified file is preserved in `backups/`.

## Every modified file

| File | Change | Backup |
|---|---|---|
| `/etc/environment` | Removed `LIBVA_DRIVER_NAME=nvidia`, `GBM_BACKEND=nvidia-drm`, `__GLX_VENDOR_LIBRARY_NAME=nvidia`, `NVD_BACKEND=direct`. Replaced with an explanatory comment pointing at the new mechanism. Same file mode (`644`) and ownership (`root:root`) preserved. | `backups/environment.before` (pre-fix), full diff in `backups/environment.diff` |

No other pre-existing files were modified. mkinitcpio, kernel command
line, SDDM's `DisplayServer=x11` setting, and niri's own configuration
were deliberately left untouched — none of them were part of the
confirmed root cause.

## Every installed file (new, did not exist before)

| File | Mode/Owner | Purpose |
|---|---|---|
| `/usr/local/bin/detect-gpu-mode.sh` | `0755 root:root` | Detects which GPU the firmware flagged as primary (`boot_vga`) and writes `GBM_BACKEND` conditionally. See `DETECTION.md` for the detection logic itself. |
| `/usr/local/bin/nvidia-offload` | `0755 root:root` | PRIME render-offload wrapper — runs a single command on the NVIDIA GPU regardless of which GPU is currently primary. |
| `/etc/systemd/system/gpu-mode-detect.service` | `0644 root:root` | systemd oneshot service that runs `detect-gpu-mode.sh` early at boot, before any login is possible. |

Generated at runtime (tmpfs, **not** persistent, regenerated fresh every
boot):

| File | Purpose |
|---|---|
| `/run/environment.d/90-gpu-mode.conf` | Written by `gpu-mode-detect.service` each boot; contains `GBM_BACKEND=nvidia-drm` only when NVIDIA is the sole display GPU, otherwise empty of that variable. Read by `systemd-environment-d-generator` at `systemd --user` startup. |

## Every environment variable removed (from `/etc/environment`, global scope)

| Variable | Old value | Disposition |
|---|---|---|
| `LIBVA_DRIVER_NAME` | `nvidia` | Removed permanently. `libva` auto-selects the correct driver per render node. |
| `GBM_BACKEND` | `nvidia-drm` | Removed from static config; now set **conditionally** at boot by `gpu-mode-detect.service` (present only when NVIDIA is the sole display GPU). |
| `__GLX_VENDOR_LIBRARY_NAME` | `nvidia` | Removed permanently from global scope. `libglvnd` auto-selects the correct GLX/EGL vendor per GPU. Reintroduced **only** inside `nvidia-offload`, scoped to a single invoked process. |
| `NVD_BACKEND` | `direct` | Removed. Only meaningful together with `LIBVA_DRIVER_NAME=nvidia`, which is gone. |

## Every new component and what it does

### `gpu-mode-detect.service`

```ini
[Unit]
Description=Detect active GPU topology (Discrete vs Hybrid) and set GBM_BACKEND accordingly
Documentation=https://wiki.archlinux.org/title/PRIME
After=systemd-udevd.service
Before=systemd-user-sessions.service display-manager.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/detect-gpu-mode.sh

[Install]
WantedBy=multi-user.target
```

`Before=systemd-user-sessions.service display-manager.service` guarantees
detection completes, and the correct `GBM_BACKEND` state is already
written, before SDDM (or any other login) can start. Enabled via
`systemctl enable gpu-mode-detect.service` (persists across reboots).

### `nvidia-offload`

```sh
#!/bin/sh
export __NV_PRIME_RENDER_OFFLOAD=1
export __NV_PRIME_RENDER_OFFLOAD_PROVIDER=NVIDIA-G0
export __GLX_VENDOR_LIBRARY_NAME=nvidia
export __VK_LAYER_NV_optimus=NVIDIA_only
exec "$@"
```

Standard Arch Wiki PRIME render-offload pattern. Usage:
`nvidia-offload <command>` (e.g. `nvidia-offload glxinfo -B`,
`nvidia-offload steam`).

## Detection flow

See `DETECTION.md` for the full design-review rationale (why `lspci`,
DRM connector status, and framebuffer ownership were rejected in favor of
`boot_vga`). Summary of the final flow, run once per boot by
`gpu-mode-detect.service` before any login is possible:

1. Walk every PCI device's `boot_vga` sysfs attribute
   (`/sys/bus/pci/devices/*/boot_vga`). Find the one device (if any)
   where it reads `1` — the firmware-flagged primary VGA device.
2. Read that device's `vendor` attribute.
   - `0x10de` (NVIDIA) → `MODE=discrete` (NVIDIA is the sole display GPU;
     `GBM_BACKEND=nvidia-drm` is required).
   - anything else → `MODE=hybrid` (a non-NVIDIA GPU is driving the
     panel; `GBM_BACKEND` must stay unset).
3. **Fallback**, only if no device has `boot_vga=1` at all (rare, some
   firmware doesn't populate it): scan for any non-NVIDIA display-class
   PCI device (`class 0x030000`) at all. If found, `MODE=hybrid`,
   otherwise `MODE=discrete`.
4. Write the result to `/run/environment.d/90-gpu-mode.conf`.

## PRIME render offload workflow

Regardless of BIOS mode, to force a specific application onto the NVIDIA
GPU:

```sh
nvidia-offload <command>
```

This sets `__NV_PRIME_RENDER_OFFLOAD=1`,
`__NV_PRIME_RENDER_OFFLOAD_PROVIDER=NVIDIA-G0`,
`__GLX_VENDOR_LIBRARY_NAME=nvidia`, and `__VK_LAYER_NV_optimus=NVIDIA_only`
for that single process only — never globally. Confirmed working in
Hybrid mode: `nvidia-offload` correctly forces rendering onto NVIDIA while
the default (unwrapped) rendering path correctly stays on the Intel iGPU.
See `VALIDATION.md` ("NVIDIA offload") for the full `glxinfo -B` output
from both paths.

## Why two different delivery mechanisms were needed (SDDM vs niri)

The SDDM greeter (`sddm-greeter-qt6`) is spawned directly by
`sddm-helper` after PAM authentication — it is **not** a `systemd --user`
managed process, so it never sees `/run/environment.d` at all. Its
environment comes exclusively from `/etc/environment` via
`pam_env.so` (`/etc/pam.d/sddm-greeter`). That's why removing the three
unnecessary variables from `/etc/environment` was the correct and
sufficient fix for the greeter crash.

niri, by contrast, is started via `niri-session` running
`systemctl --user --wait start niri.service` — exactly the class of
process that inherits whatever `systemd --user` exports, which is
populated from `/run/environment.d` (among other locations) by
`systemd-environment-d-generator` at `systemd --user` startup. That's why
`GBM_BACKEND` is delivered through `/run/environment.d` instead of
`/etc/environment` — it needs to reach niri, not the greeter, and needs
to vary by detected topology rather than being static.
