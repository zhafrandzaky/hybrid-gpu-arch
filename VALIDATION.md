# Validation — Hybrid GPU Boot Fix

All items below were verified directly against this machine — either
during the design/implementation phase (pre-reboot) or live, after the
BIOS was actually switched to Hybrid/Dynamic mode and the machine
rebooted. Raw command output backing every item here is saved under
`diagnostics/`.

## Journal analysis

**Performed during root-cause investigation, pre-fix.** The persistent
systemd journal (`journalctl --list-boots`) still held four short-lived
boots (~1 minute of uptime each) immediately preceding the revert-to-
Discrete boot — the four failed Hybrid-mode attempts. All four showed an
**identical** crash signature:

```
nvidia 0000:01:00.0: [drm] Cannot find any crtc or sizes
...
sddm-greeter-qt6[...]: QGLXContext: Failed to create dummy context
sddm-greeter-qt6[...]: QRhiGles2: Failed to create temporary context
sddm-greeter-qt6[...]: Failed to create RHI (backend 2)
sddm-greeter-qt6[...]: Failed to initialize graphics backend for OpenGL.
systemd-coredump[...]: Process ... (sddm-greeter-qt) ... signal 6/ABRT
```

Full excerpt from one such boot: `diagnostics/journal-failed-hybrid-boot-example.txt`

This is what established the root cause with certainty rather than
inference — see `ROOT_CAUSE.md`.

## boot_vga detection

**Verified twice: once in Discrete mode (pre-fix, design-review phase),
once in Hybrid mode (post-fix, live, post-reboot).**

Discrete mode (design-review phase, single GPU on the bus):

```
/sys/bus/pci/devices/0000:01:00.0/boot_vga = 1   vendor = 0x10de (NVIDIA)
```

Hybrid mode (live, current boot, both GPUs on the bus):

```
device: /sys/bus/pci/devices/0000:00:02.0/  vendor: 0x8086  boot_vga: 1  driver: i915
device: /sys/bus/pci/devices/0000:01:00.0/  vendor: 0x10de  boot_vga: 0  driver: nvidia
```

Full output: `diagnostics/boot_vga-detection.txt`. The detected mode
(`hybrid`) matches `/run/environment.d/90-gpu-mode.conf`'s content for
this boot, and matches reality (the Intel iGPU is in fact driving the
panel — confirmed by the `glxinfo` results below).

## SDDM validation

**Live, current Hybrid-mode boot.** Checked the current boot's journal
for the exact crash signature seen in the four failed attempts — it is
**absent**. The greeter startup sequence completed cleanly:

```
sddm[...]: Greeter session started successfully
sddm-greeter-qt6[...]: Adding view for "eDP-2" QRect(0,0 1920x1080)
sddm[...]: Message received from greeter: Login
```

No `QGLXContext`/`QRhiGles`/`SIGABRT`/coredump anywhere in this boot's
journal. Full excerpt: `diagnostics/journal-successful-hybrid-boot.txt`.
Service status: `diagnostics/gpu-mode-service-status.txt`.

## Hybrid boot

**Confirmed live.** `journalctl --list-boots` shows the current boot
started at `2026-07-15 02:56:14` and was still running normally at the
time of this validation (over 20 minutes of uptime, no crash, no forced
reboot). `lspci -k` at this boot shows both GPUs enumerated:

```
00:02.0 VGA compatible controller: Intel Corporation Raptor Lake-S UHD Graphics (rev 04)
	Kernel driver in use: i915
01:00.0 VGA compatible controller: NVIDIA Corporation AD107M [GeForce RTX 4050 Max-Q / Mobile] (rev a1)
	Kernel driver in use: nvidia
```

Full output: `diagnostics/lspci-k.txt`.

## Niri login

**Confirmed live.** `niri.service` (systemd --user unit) is active and
running:

```
● niri.service - A scrollable-tiling Wayland compositor
     Active: active (running) since Wed 2026-07-15 02:56:30 WITA; 21min ago
   Main PID: 913 (niri)
     ├─ 913 niri --session
     ├─ 973 wl-paste --type text --watch cliphist store
     ├─ 975 wl-paste --type image --watch cliphist store
     ├─1266 xwayland-satellite :1 ...
     └─1267 Xwayland :1 ...
```

Niri's own debug log confirms it picked the internal panel correctly:
`putting output eDP-2 at x=0 y=0`, mode `1920x1080 @ 144Hz`. Critically,
`systemctl --user show-environment` for this session shows **no
`GBM_BACKEND` variable at all** — exactly as designed for Hybrid mode
(mesa's default GBM backend serves the iGPU correctly without it). No
`__GLX_VENDOR_LIBRARY_NAME`, `LIBVA_DRIVER_NAME`, or `NVD_BACKEND` present
either — confirming the `/etc/environment` cleanup took effect. Full
output: `diagnostics/niri-service-status.txt`.

DRM device mapping on this boot: `card1` → `nvidia` driver, `card2` →
`i915` driver (no bound driver on `card0`).

## NVIDIA offload

**Confirmed live**, using the actual installed `/usr/local/bin/nvidia-offload`:

Default rendering path (no offload) — correctly uses the Intel iGPU:

```
OpenGL vendor string: Intel
OpenGL renderer string: Mesa Intel(R) Graphics (RPL-S)
OpenGL core profile version string: 4.6 (Core Profile) Mesa 26.1.3-arch1.2
```
(`diagnostics/glxinfo-intel-default.txt`)

`nvidia-offload glxinfo -B` — correctly forces rendering onto NVIDIA:

```
OpenGL vendor string: NVIDIA Corporation
OpenGL renderer string: NVIDIA GeForce RTX 4050 Laptop GPU/PCIe/SSE2
OpenGL core profile version string: 4.6.0 NVIDIA 610.43.02
```
(`diagnostics/glxinfo-nvidia-offload.txt`)

This is the complete, correct Optimus/Hybrid behavior: power-efficient
default rendering on the iGPU, full on-demand access to the dGPU via a
single wrapper command.

## Final conclusions

| Check | Result |
|---|---|
| Root cause identified with certainty (not inference) | ✅ Confirmed via identical journal crash signature across 4 independent failed boots |
| Fix installed on the live system | ✅ Confirmed — installed file timestamps, live `/etc/environment` content, live service status |
| Machine actually rebooted into Hybrid BIOS mode | ✅ Confirmed — `lspci -k` shows both GPUs, current boot started 2026-07-15 02:56:14 |
| SDDM greeter no longer crashes in Hybrid mode | ✅ Confirmed — crash signature absent from current boot's journal, greeter completed and accepted login |
| niri starts and runs stably in Hybrid mode | ✅ Confirmed — `niri.service` active 20+ minutes, correct output/mode picked, no `GBM_BACKEND` present as designed |
| Default rendering uses the Intel iGPU (power-efficient default) | ✅ Confirmed — `glxinfo -B` reports Intel/Mesa |
| PRIME render offload reaches the NVIDIA GPU on demand | ✅ Confirmed — `nvidia-offload glxinfo -B` reports NVIDIA |
| Discrete mode still works (not regressed) | ⚠️ Not re-tested after this fix (would require switching BIOS back to Discrete and rebooting again). The detection logic was verified against real Discrete-mode `boot_vga` data during the design-review phase (see above), and the removed variables were confirmed unnecessary for Discrete-mode correctness (`libglvnd`/`libva` auto-detection), so regression risk is low — but this line item should be checked off manually the next time the machine is booted in Discrete mode. |
