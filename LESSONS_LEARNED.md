# Lessons Learned — Hybrid GPU Boot Fix

This is a distilled, retrospective view of the investigation documented in
full elsewhere in this archive. Where `ROOT_CAUSE.md` and `DETECTION.md`
give the complete technical record, this document extracts the general,
transferable lessons — useful both for revisiting this machine years from
now and for anyone facing a similar Intel/NVIDIA Hybrid laptop problem on
Linux.

## Executive summary

A laptop that booted perfectly in BIOS "Discrete" GPU mode produced a
permanent black screen in BIOS "Hybrid/Dynamic" mode. The cause was not a
missing driver, a bad kernel parameter, or broken firmware — it was a
handful of environment variables in `/etc/environment` that hardcoded
NVIDIA as the only possible rendering GPU, unconditionally, for every
session on the system. Those variables were correct for the one BIOS mode
that had ever been tested, and silently wrong for the other. The fix
replaces static, hardcoded GPU vendor selection with **boot-time
detection** of whichever GPU the firmware actually flags as primary, so
the configuration is correct in either BIOS mode without being tied to
either one. See `ROOT_CAUSE.md` for the full technical account and
`VALIDATION.md` for proof it now works.

## Root cause

`/etc/environment` unconditionally set `GBM_BACKEND=nvidia-drm`,
`__GLX_VENDOR_LIBRARY_NAME=nvidia`, `LIBVA_DRIVER_NAME=nvidia`, and
`NVD_BACKEND=direct`, loaded into every PAM session — including the SDDM
greeter — via `pam_env.so`. In Hybrid mode, the internal display panel is
driven by the Intel iGPU, not NVIDIA; NVIDIA has no display output at all
in that mode (`Cannot find any crtc or sizes` — expected, harmless
behavior). The SDDM greeter, forced to use the NVIDIA GLX vendor library
by the hardcoded environment variable, tried to create an OpenGL context
against an X server that had no usable NVIDIA GLX surface, failed, and
crashed with `SIGABRT`. Nothing was ever drawn to the screen — hence the
permanent black screen, before niri or any user session even started.
Full evidence (identical across four independently reproduced boot
failures) is in `ROOT_CAUSE.md`.

## Why the original configuration failed

The configuration was not wrong in isolation — it was wrong because it
encoded an assumption about hardware topology (**"NVIDIA is always the
GPU driving the display"**) as a static fact, when it is actually a
runtime-variable condition controlled by firmware. The variables were
almost certainly set once, when the machine was only ever used in
Discrete mode, and never revisited when Hybrid mode entered the picture.
This is a common failure pattern with hardware-conditional configuration:
it works indefinitely, silently, until the condition it assumed changes —
at which point the failure looks unrelated to its actual cause, because
nothing in the configuration file itself references "Discrete mode" or
"Hybrid mode" at all.

## Why global GPU vendor overrides are dangerous

- They apply to **every process on the system**, including ones that have
  nothing to do with the reason the variable was originally set —
  including, in this case, the display manager's own login screen. A
  variable meant to tune one application's rendering path took down the
  entire graphical login before any user code ran.
- They **silently stop being true** the moment the underlying hardware
  configuration changes (a BIOS setting, a docking station, a driver
  update that changes which GPU owns the display) — with no error at the
  point the variable is set, only a failure much later, in an unrelated
  process, that looks nothing like a configuration problem.
- Some of them were not needed at all. `__GLX_VENDOR_LIBRARY_NAME` and
  `LIBVA_DRIVER_NAME` exist so that a user can *override* automatic
  vendor selection when they specifically want to; `libglvnd` and `libva`
  already auto-select the correct vendor per GPU device without any
  override. Setting them globally, "just in case," converts a
  self-correcting default into a single point of failure.
- The one variable that was genuinely necessary (`GBM_BACKEND`, because
  GBM has no vendor-neutral dispatch layer the way GLX/EGL do) is exactly
  the kind of setting that should never be hardcoded for this reason: its
  correct value is a direct function of which GPU is physically driving
  the display, which is precisely the thing that changes between BIOS
  modes.

**General rule drawn from this incident**: any environment variable whose
correct value depends on *which piece of hardware is currently active*
should never be a static file — it should be computed at the point where
that hardware's identity is knowable, and only then.

## Why the final architecture is more robust

- The three variables that were never actually necessary were removed
  entirely, with no replacement, restoring the self-correcting default
  behavior that `libglvnd`/`libva` already provide.
- The one variable that is genuinely hardware-dependent (`GBM_BACKEND`)
  is now computed **fresh, at every boot**, by a dedicated detection
  service that runs before any login is possible — so its value is always
  correct for whatever the current hardware state actually is, rather
  than for whatever it was assumed to be when the file was last edited.
- The mechanism that delivers it (`/run/environment.d`, a
  machine-generated, boot-scoped location) is architecturally distinct
  from hand-maintained admin configuration (`/etc/environment`) —
  generated state and human-authored state are no longer mixed in the
  same file, which is what allowed the stale assumption to persist
  unnoticed in the first place.
- Per-application GPU forcing (for the cases where a user *does* want a
  specific GPU regardless of what's primary) was moved to an explicit,
  opt-in wrapper (`nvidia-offload`) instead of a global default — the
  difference between "available when asked for" and "imposed on
  everything."

This design was validated against the real, live hardware in both
directions (NVIDIA primary and Intel primary) — see `VALIDATION.md`.

## Why `boot_vga` was selected over the alternatives

Each rejected alternative failed for a different, specific reason — not
because they were sloppy, but because each encoded an assumption that
happened to be true in this exact configuration and was not guaranteed to
remain true:

- **`lspci -k | grep i915`** — worked, but hardcoded the literal driver
  name "i915," and `pciutils`'s own documentation states plainly that its
  default text output is not guaranteed stable across versions for
  scripting. Intel's ongoing transition of newer iGPUs to the `xe` driver
  (already listed as an available alternative module for this exact
  hardware) makes a driver-name-specific check a ticking time bomb.
- **DRM connector status** — answers "is this connector cabled," not
  "which GPU is primary." The same physical panel was named differently
  by each driver (`DP-2` vs `eDP-2`) during this very investigation,
  which alone disqualifies connector names as a stable identifier.
- **Framebuffer ownership** (`fbcon ... is primary device`) — turned out
  to be a module-load-order race that happened to produce the right
  answer only because NVIDIA wasn't competing for the framebuffer console
  in this specific configuration. A single unrelated kernel parameter
  change (`nvidia-drm.fbdev=1`) would have made this outcome
  non-deterministic.
- **`i915`-specific detection of any kind** — the general problem with
  all of the above is that they detect a specific *driver*, when the
  actual question is which *GPU* is primary. Driver names change over
  time (i915 → xe is already happening); GPU identity, expressed through
  the firmware's own `boot_vga` flag, does not.
- **`boot_vga`** answers the actual question directly, from firmware,
  before any driver is even involved, using a vendor ID rather than a
  driver name — so it doesn't care whether the non-NVIDIA GPU is
  currently `i915`, `xe`, `amdgpu`, or something not yet written. It was
  also the only method that generalizes correctly to hardware-MUX laptops
  (where both GPUs remain enumerated in every BIOS mode, unlike this
  laptop's mux-less design) — a portability property none of the other
  methods have. Full comparison in `DETECTION.md`.

## General lessons for future Linux/NVIDIA Hybrid systems

1. **Never hardcode a GPU vendor globally** unless you have verified, and
   will continue to guarantee, that only one GPU can ever be present.
   On a laptop with a BIOS-level GPU-mode switch, that guarantee does not
   hold.
2. **Prefer runtime detection over static assumption** for anything whose
   correctness depends on current hardware state — compute it at boot,
   not once by hand.
3. **Detect by vendor ID or firmware-level signal, not by driver name.**
   Driver names change (i915 → xe is a live example); PCI vendor IDs and
   firmware flags like `boot_vga` do not.
4. **Check the persistent systemd journal before assuming logs are
   lost.** The four failed boots that proved this root cause were only
   recoverable because `journalctl -b -N` still held them — this was the
   single highest-value diagnostic step in the entire investigation.
5. **Not every environment variable that "worked" was actually
   necessary.** Two of the four removed variables (`__GLX_VENDOR_LIBRARY_NAME`,
   `LIBVA_DRIVER_NAME`) were redundant even in the mode where they
   appeared to be required — auto-detection already handled it. Removing
   unnecessary global configuration reduces the surface area for exactly
   this class of bug.
6. **Separate machine-generated state from hand-authored configuration.**
   Mixing "things a human decided" and "things that depend on current
   hardware" in the same file is what let a stale assumption hide for as
   long as it did.
7. **Reserve global environment forcing for things that are actually
   global**, and use explicit, opt-in wrappers (like `nvidia-offload`)
   for anything that should only apply when specifically requested.

## What I would do differently if starting from scratch

- I would design the `GBM_BACKEND` detection mechanism (or an equivalent)
  **before** ever hardcoding a GPU-specific override in
  `/etc/environment`, rather than retrofitting it after a failure. Any
  laptop with a BIOS Hybrid/Discrete switch should be assumed, from day
  one, to need conditional GPU configuration.
- I would check `journalctl --list-boots` immediately when a boot-time
  regression appears, before doing anything else — it turned out to
  contain the entire proof of root cause, and reaching it earlier would
  have shortened the investigation.
- I would use `boot_vga` (or an equivalent firmware-level, vendor-ID
  based signal) as the default detection method from the start, rather
  than reaching for `lspci`/driver-name matching first — the failure
  modes of driver-name detection (the i915 → xe transition in
  particular) were foreseeable in advance, not just in hindsight.
- I would avoid setting any GPU-vendor environment variable globally
  unless verifying, explicitly, that the machine can never have more than
  one GPU capable of driving a display — and I would write that
  assumption down in a comment next to the variable, so a future change
  in hardware configuration has something to contradict.
