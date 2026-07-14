# GPU Mode Detection — Design Review

> For a condensed version of the rationale below, see the "Why `boot_vga`
> was selected over the alternatives" section of `LESSONS_LEARNED.md`.

`gpu-mode-detect.service` needs to answer one question, once per boot,
before any login is possible: **is NVIDIA the sole display GPU (Discrete
mode), or is a different GPU driving the panel (Hybrid mode)?** This
document records the design review performed before finalizing the
detection logic, comparing every method considered.

## Why `lspci -k | grep "Kernel driver in use: i915"` (initial draft) was rejected

This was the first working version and correctly reproduced the
empirical distinction (i915 bound = Hybrid, i915 absent = Discrete). It
was rejected as the **long-term** implementation for two concrete
reasons:

1. **`lspci`'s own documentation disclaims output stability for
   scripting.** `man lspci`: *"If you intend to process the output of
   lspci automatically, please use one of the machine-readable output
   formats (-m, -vm, -vmm)... All other formats are likely to change
   between versions of lspci."* The default `-k` text format used here is
   explicitly not guaranteed stable across `pciutils` versions.
2. **It hardcodes the driver name "i915".** Intel is actively
   transitioning newer iGPU generations to a new kernel driver, `xe`,
   which is intended to eventually supersede `i915`. This is not
   theoretical on this exact machine: `lspci -k` on this hardware lists
   `Kernel modules: i915, xe` for the Raptor Lake-S iGPU — `xe` is
   already available as an alternative module for this silicon. A check
   hardcoded to the literal string "i915" would silently misclassify the
   system as Discrete if a future kernel/driver default ever binds this
   iGPU to `xe` instead.

## Why DRM connector status was rejected

Considered: `/sys/class/drm/*/status` (does a specific connector report
"connected"?).

- Answers "is this connector cabled," not "which GPU is primary" — a
  different question than the one that actually matters here.
- Connector naming is not a stable cross-driver identifier. During the
  original crash investigation, the **same physical internal panel** was
  reported as `DP-2` by the NVIDIA driver and as `eDP-2` by the Intel
  driver / SDDM greeter, in the same boot sequence.
- NVIDIA registers connector objects even when nothing is physically
  wired to them (`nvidia-modeset: WARNING: GPU:0: Unable to read EDID for
  display device DP-2` appeared on every failed boot) — "a connector
  object exists" does not reliably mean "this GPU drives the display."
- Requires extra indirection to correlate a specific connector back to
  its owning PCI device, and is vulnerable to false positives from
  external monitors plugged into either GPU's ports.

## Why framebuffer ownership was rejected

Considered: `fbcon: ... is primary device` (from kernel log), or
`/sys/class/graphics/fb0/name`.

- This was a **module-load-order race outcome** in the captured logs, not
  a firmware-level fact. `i915` won fb0 ownership only because NVIDIA
  wasn't competing for it (`nvidia-drm.fbdev` is not set on this system).
  If that kernel parameter is ever added later for other reasons, the
  outcome becomes genuinely timing-dependent rather than deterministic.
- Depends on parsing `dmesg`/kernel log text (no format guarantee), or on
  the fbdev/fbcon subsystem being enabled and populated at all — not
  guaranteed on every kernel configuration.
- Correct only by coincidence in this exact configuration; not a real
  invariant.

## Why `boot_vga` was selected

`/sys/bus/pci/devices/<addr>/boot_vga` is a PCI-core attribute (`0`/`1`)
set by the kernel during early PCI bus enumeration, based on which VGA
device the firmware/BIOS actually activated at POST — **before any GPU
driver probes or binds**. Verified empirically on this exact machine in
both modes:

```
Discrete mode: /sys/bus/pci/devices/0000:01:00.0/boot_vga = 1   vendor 0x10de (NVIDIA)
Hybrid mode:   /sys/bus/pci/devices/0000:00:02.0/boot_vga = 1   vendor 0x8086 (Intel)
               /sys/bus/pci/devices/0000:01:00.0/boot_vga = 0   vendor 0x10de (NVIDIA)
```

| Axis | `boot_vga` |
|---|---|
| Reliability | High — confirmed live on this exact hardware in both BIOS modes |
| Stability across kernel updates | High — decades-old PCI/VGA-arbitration infrastructure, plain `0`/`1` value, no text parsing, no driver name referenced anywhere |
| NVIDIA Open DKMS compat | Fully independent of driver — works whether nvidia, nouveau, or nothing is bound |
| Intel i915 compat | Independent of whether the Intel side binds as `i915`, `xe`, or is unbound — immune to the ongoing driver transition |
| Discrete/Hybrid switching compat | Matches this laptop's confirmed mux-less behavior exactly |
| Portability to other laptops | Highest of all methods considered — the only one that also correctly handles **hardware-MUX** laptops (both GPUs permanently PCI-enumerated in every mode, only physical display routing changes), not just mux-less designs like this one |

`udev` was also considered explicitly, but is not a competing detection
*signal* — it is a rules/query layer over the same underlying sysfs data
already discussed. It would only be relevant as an alternative *trigger*
mechanism (e.g. reacting to GPU hot-plug events), which this hardware
doesn't need: the BIOS GPU-mode setting only takes effect after a full
power cycle, so the existing boot-time oneshot service (ordered
`Before=systemd-user-sessions.service display-manager.service`) is
already the correct level of complexity.

## Fallback logic

`boot_vga` is mature, thoroughly-exercised kernel code (originally built
for legacy VGA arbitration in multi-GPU X servers), but in the rare case
some firmware doesn't populate it on any device, the detection script
falls back to a second, still driver-name-agnostic check: does any
**non-NVIDIA display-class PCI device** (`class 0x030000`) exist on the
bus at all? If yes → hybrid; if no → discrete. This degrades gracefully
instead of silently misdetecting, at the cost of not correctly
distinguishing true hardware-MUX laptops in that specific fallback path
(a narrower limitation than the primary check, and only relevant if
`boot_vga` is unavailable in the first place).

## Design trade-offs

- `boot_vga` requires no external tools (`lspci`/`pciutils`) — pure
  sysfs reads — which is both a portability win (fewer dependencies) and
  a small maintainability cost (raw sysfs paths are slightly less
  self-documenting than a well-known CLI tool's output, mitigated here
  with explicit comments in `detect-gpu-mode.sh`).
- The design deliberately does not attempt to handle runtime GPU hot-plug
  (e.g. via a udev trigger) because this hardware's BIOS GPU-mode switch
  requires a full reboot to take effect — building for hot-plug would be
  solving a problem this laptop doesn't have.
- The fallback path trades some precision (doesn't distinguish
  hardware-MUX topology) for guaranteed graceful degradation instead of
  silent misdetection — considered an acceptable trade-off given how rare
  a missing `boot_vga` attribute is on real x86 hardware.

Verification performed on the final script: `bash -n` (syntax) and
`shellcheck -S error` both passed clean (also verified clean at
shellcheck's full default severity, beyond what was strictly required).
