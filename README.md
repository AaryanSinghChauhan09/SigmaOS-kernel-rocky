# SigmaOS-kernel-rocky

Rocky kernel meta-component — dnf package plan, dracut modules,
kernel command line. Rocky member of the `SigmaOS-kernel-<distro>`
variant family.

- **Category:** Boot / Kernel
- **Language:** Rust
- **Provides:** kernel, rocky-kernel-profile, dracut-plan, kernel-cmdline

## What it does

- **`ROCKY_KERNEL_PACKAGES`** — ordered dnf set: `kernel
  kernel-core kernel-modules kernel-modules-extra kernel-headers
  kernel-tools kernel-devel dracut grub2-tools-efi grub2-tools-pc
  shim-x64 linux-firmware`.
- **`RT_KERNEL_PACKAGE`** — `kernel-rt` real-time flavor marker.
- **`DRACUT_MODULES`** — `add_dracutmodules` entries for
  `/etc/dracut.conf.d/sigmaos.conf` (storage/fs/network).
- **`KernelParams`** — root spec + **`ro` default** +
  `DEFAULT_EXTRA` (`quiet splash`); `--no-defaults`/`--extra`
  overrides; whitespace rejected.
- **`install_plan`** — ordered `InstallStep`s: dnf → dracut.conf.d →
  `dracut --regenerate-all --force` → grub2-mkconfig /
  kernel-install / bless-boot / bootctl UKI → bootloader cmdline.
- **`render_dracut_conf`/`render_dnf_step`** — config/command text.

## CLI

```sh
sigmaos-kernel-rocky params 'UUID=1234-ABCD' --extra foo=bar
sigmaos-kernel-rocky plan 'UUID=x' --rw
sigmaos-kernel-rocky modules|conf|packages|rt|demo
```

## Honest limits

Plan/config *generation* only — does not run dnf, dracut, or
bootloaders. Replaces the placeholder `State` machine with a real
tested implementation (siblings: `SigmaOS-kernel-rhel`, `SigmaOS-kernel-ubuntu`,
`SigmaOS-kernel-debian`, `SigmaOS-kernel-fedora`,
`SigmaOS-kernel-arch`, `SigmaOS-kernel-gentoo`,
`SigmaOS-kernel-zorin`, `SigmaOS-kernel-mint`,
`SigmaOS-kernel-vanilla`).

## See Also

- [SigmaOS-kernel](https://github.com/AaryanSinghChauhan09/SigmaOS-kernel) — Kernel interface for SigmaOS userspace — read-only inspection: release/version, boot cmdline, loaded modules, sysctl params, feature probes (namespaces, cgroups, eBPF, io_uring, LSM)
- [SigmaOS-system-profile](https://github.com/AaryanSinghChauhan09/SigmaOS-system-profile) — system profiles
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers

## Build & Test

```sh
cargo build
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
```

Part of the [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS)
multi-repository component ecosystem.

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
