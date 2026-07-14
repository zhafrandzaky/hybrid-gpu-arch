# Prompts Used — Hybrid GPU Boot Fix

This is a record of the significant instructions given during this
work, organized by phase, so the reasoning and constraints behind each
decision can be reconstructed without the original conversation.

## Phase 1 — Diagnosis (read-only audit)

> Perform a COMPLETE READ-ONLY audit. DO NOT: edit any file, regenerate
> initramfs, reinstall packages, change bootloader, change BIOS, remove
> environment variables, create commits, make any fixes. Your task is
> ONLY to investigate.
>
> Please inspect everything that could affect Hybrid GPU boot, including:
> kernel parameters, NVIDIA configuration, Intel iGPU support, PRIME
> configuration, DRM/KMS configuration, mkinitcpio, modprobe
> configuration, initramfs modules, environment variables, SDDM
> configuration, Wayland session startup, Niri configuration, XDG
> session configuration, Vulkan/OpenGL stack, libva configuration,
> firmware, graphics-related systemd services, udev rules, package
> versions, Arch-specific recommendations for NVIDIA Open + Hybrid
> laptops.
>
> For every finding provide: confidence (High/Medium/Low), why it may
> cause the black screen, evidence, whether it should be changed.
>
> At the end provide: (1) most likely root cause ranked by probability,
> (2) safest fix order (without applying it), (3) which issue should be
> tested first, (4) which findings are optimizations only.

Included full system context: Lenovo LOQ, Intel iGPU + NVIDIA RTX 4050,
Arch Linux, Linux LTS, Niri (Wayland), SDDM, NVIDIA Open DKMS, kernel
command line, `mkinitcpio.conf` contents, current environment variables,
and `lspci` output — with the explicit behavior description: Discrete
mode boots normally, Hybrid/Dynamic mode produces a permanent black
screen before the desktop, BIOS reverted to Discrete to keep the machine
usable.

## Phase 2 — Implementation directive

> The previous investigation has already identified the root cause of the
> Hybrid GPU boot failure. This task is now to implement the permanent
> fix. IMPORTANT: This is my daily-driver Arch Linux host. Do NOT rush to
> apply the smallest possible fix. Instead, implement the solution that
> follows current Arch Linux, NVIDIA Open DKMS, Optimus, Wayland, and
> SDDM best practices. The goal is not merely to make this laptop boot.
> The goal is to leave the graphics stack in a clean, maintainable,
> future-proof state.
>
> **SAFETY**: Before modifying anything: identify every file that will be
> changed, create a timestamped backup of every file, preserve ownership,
> preserve permissions, preserve timestamps when possible, calculate
> checksums. If additional files become necessary during implementation,
> back them up before modifying them. Do NOT delete the backups after
> implementation. Keep every backup until I explicitly confirm that
> Hybrid mode boots successfully.
>
> **IMPLEMENTATION**: Review the confirmed root cause together with the
> current Arch Wiki recommendations. Determine the correct long-term
> architecture for: NVIDIA Open DKMS, Hybrid/Optimus, Wayland, SDDM,
> Niri, Intel iGPU, PRIME render offload, GBM, EGL, GLX, VA-API. Do NOT
> simply delete environment variables. Instead determine: which variables
> should exist, where they should live, whether they should be global,
> whether they should be session-specific, whether they should be
> NVIDIA-only, whether they should be conditionally applied. If a cleaner
> solution exists than modifying `/etc/environment`, prefer that
> solution.
>
> **VALIDATION**: After implementation, verify: configuration consistency,
> no conflicting environment variables, no duplicated configuration, no
> stale NVIDIA settings, no obsolete Optimus configuration, no broken
> SDDM configuration. Explain every change and why it is considered best
> practice.
>
> **STOP**: Do NOT reboot. Do NOT restart the display manager. Do NOT ask
> me to log out. Do NOT switch the BIOS. Do NOT remove any backup
> automatically. Assume the implementation is experimental until I
> confirm a successful Hybrid boot. Stop after all changes have been
> completed. Provide: every modified file, every backup location, every
> command executed, why each change was necessary, how to manually roll
> back if required. I will manually: 1. reboot 2. enter BIOS 3. switch to
> Hybrid mode 4. test the boot myself. Do not continue beyond that point.

This is the directive that established the entire architecture: the
`/etc/environment` cleanup, the conditional `GBM_BACKEND` mechanism, the
`nvidia-offload` wrapper, and the full backup/rollback discipline
followed throughout.

## Phase 3 — Architecture review (before applying anything)

Before the installer was run, two specific verification/review requests
were made:

> Please verify that SDDM's PAM/session startup on my Arch installation
> actually consumes `/run/environment.d` before login. Cite the mechanism
> (systemd-environment-d-generator, PAM, or SDDM startup path). If
> `/run/environment.d` is not guaranteed to be visible to SDDM, redesign
> the solution before applying it.

This led to confirming (via the `environment.d(5)` man page's
APPLICABILITY section, plus reading `/etc/pam.d/sddm-greeter` and
`/etc/pam.d/system-login` directly) that the SDDM greeter and niri use
two structurally different environment-delivery paths — no redesign was
needed, but the mechanism had to be proven, not assumed.

> Before applying the implementation, perform one final design review of
> the GPU mode detection logic. The current implementation detects GPU
> mode using: `lspci -k | grep "Kernel driver in use: i915"`. Please
> evaluate whether this is the most reliable long-term detection method.
> Consider alternatives such as: `/sys/class/drm`, DRM connectors,
> framebuffer ownership, primary DRM device, udev, kernel sysfs, any
> other kernel interface. Requirements: Do NOT modify the implementation
> yet. Do NOT change any files. Do NOT apply the installer. For each
> alternative explain: reliability, stability across kernel updates,
> compatibility with NVIDIA Open DKMS, compatibility with Intel i915,
> compatibility with BIOS Discrete/Hybrid switching, portability to other
> laptops. If the current lspci-based detection is actually the best
> engineering choice, explain why and explicitly recommend keeping it. If
> another method is objectively superior, explain exactly why and
> redesign only the detection logic. Do not implement anything yet.

This produced the comparison in `DETECTION.md` and the recommendation to
switch to `boot_vga`.

## Phase 4 — Implementation (applying the reviewed design)

> Update only `detect-gpu-mode.sh` with the new boot_vga-based detection
> logic. Requirements: Keep the existing architecture unchanged. Keep the
> existing service unchanged. Keep the existing runtime environment.d
> design. Keep the existing backup and rollback mechanism unchanged.
> Replace only the GPU detection implementation. Use the boot_vga
> detection with the vendor-ID fallback exactly as described in the
> architectural review. After updating: run `bash -n`, run
> `shellcheck -S error`, explain the final detection flow, show the final
> `detect-gpu-mode.sh`. Do not apply the installer yet. Do not modify my
> system yet.

`shellcheck` was not installed on the system; the user explicitly chose
to install it via `sudo pacman -S --noconfirm shellcheck` (run
themselves, due to the sudo credential not being shared between the
interactive terminal session and the tool's own session) before the
lint could be run.

## Phase 5 — Validation

Explicit "do not proceed past this point" instruction from Phase 2's
STOP section governed this phase: the user ran the installer and
switched BIOS to Hybrid mode independently, without a play-by-play in
conversation, then returned to request the documentation archive
(this document's own parent request). Live validation of the actual
Hybrid-mode boot — journal analysis, `boot_vga` state, SDDM startup
sequence, niri session state, `glxinfo` on both the default and
`nvidia-offload` rendering paths — was performed directly against the
running system while building this archive; see `VALIDATION.md` for the
full results.

## Phase 6 — Archive request (this document's origin)

> Create a complete archive of the Hybrid GPU work performed today. Do
> NOT change my system configuration. Do NOT modify any installed files.
> Do NOT uninstall anything. Do NOT regenerate initramfs. Do NOT edit
> services. Only create documentation and collect copies of the current
> configuration. [... full enumerated 12-item structure, including this
> file itself ...] Do not make assumptions. Read the current installed
> files directly from the system. Copy them exactly as they exist today.
> The resulting folder should be a complete self-contained archive that
> allows me to understand, reproduce, or reimplement the Hybrid GPU
> configuration years later, even without this conversation.

This request is also what surfaced, mid-archive, that the installer had
already been applied and the machine had already been successfully
rebooted into Hybrid mode — discovered by directly checking the live
system rather than assuming the state described in earlier turns still
held.
