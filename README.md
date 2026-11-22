# kernel-tishy

Custom kernel for [tishy](https://github.com/sunshowers/tishy): the
[OpenGamingCollective (OGC)](https://github.com/OpenGamingCollective/kernel-packages)
Fedora kernel that Bazzite ships, with a few upstream fixes layered on top,
published as a FROM-able OCI image.

The goal is to differ from Bazzite's kernel only by the patches in
[`patches/`](patches/README.md). The kernel version, the spec and the config
all match what Bazzite ships for that version.

## What it builds

1. Downloads and GPG-verifies vanilla `linux-<version>.tar.xz` from
   `cdn.kernel.org`.
2. Downloads and verifies the OGC `monolithic.patch` for the matching
   `v<version>-ogc<rev>` tag from
   [`OpenGamingCollective/linux`](https://github.com/OpenGamingCollective/linux).
3. Applies the OGC patch, then the tishy patches.
4. Builds RPMs from [`fedora/kernel.spec`](fedora/kernel.spec) with the config
   in [`fedora/config`](fedora/config).
5. Packages the RPMs into `ghcr.io/sunshowers/kernel-tishy:latest-f45-x86_64`
   (RPMs at the image root), which the tishy build consumes.

The kernel version is pinned in [`KERNEL_VERSION`](KERNEL_VERSION) and can be
overridden via the workflow dispatch input.

The RPMs have exactly the same name, version and release as Bazzite's (for
example, `kernel-core-7.3.4-ogc8.1.fc45`), and tishy installs them with `dnf5
reinstall`. This is on purpose. Bazzite ships prebuilt kernel modules (the
`kmod-*` packages, such as `xone` and `v4l2loopback`) that are built for its
exact kernel release, and the kernel refuses to load a module whose release
string doesn't match. Keeping the release the same lets those modules keep
loading. (This kernel doesn't require module signatures, and those modules
already load unsigned on Bazzite's own kernel.)

Because the release is the same, `uname -r` can't tell the two kernels apart.
To check which one is running, look at the build host and date in
`/proc/version`, or run `rpm -q --qf '%{BUILDHOST} %{BUILDTIME:date}\n'
kernel-core`.

Bazzite's kernel version has to match `KERNEL_VERSION` exactly. When Bazzite
moves to a new kernel, `dnf5 reinstall` fails and the tishy build stops, until
this repo is updated to the same version.

## Layout

```
KERNEL_VERSION              OGC tag to build (e.g. 7.3.4-ogc8)
public.key                  OGC monolithic.patch signing key
fedora/kernel.spec          OGC's Fedora kernel spec, plus the tishy patches
fedora/config               kernel config (see "Config provenance")
patches/                    tishy patches (see patches/README.md)
build.sh                    build core, shared by CI and local builds
build-local.sh              local build via podman + fedora container
oci.sh                      packages built RPMs into the scratch OCI image
.github/workflows/build.yml CI: build RPMs, package + push OCI image
```

## Spec and config provenance

`fedora/kernel.spec` is OGC kernel-packages' `fedora/kernel.spec` as of commit
`cd80e50c` (2026-11-12), with the `Patch1` declaration and `%prep` step for
the tishy patch added.

`fedora/config` is the config of the Bazzite kernel being replaced,
`7.3.4-ogc8.1.fc45`, copied from `/usr/lib/modules/<version>/config` on a
machine running it. `build.sh` runs `make olddefconfig` over it and prints
every option that changes, which for a matching kernel version should only be
toolchain version strings.

An earlier version of this repo vendored a 7.0.9 config, because OGC's
regenerated config for 7.1 had silently dropped `CONFIG_IA32_EMULATION`, KVM
and IOMMU support. The 7.3.4 config that Bazzite ships has all of these
enabled again.

## Building a new version

1. Update [`KERNEL_VERSION`](KERNEL_VERSION) to a published
   `OpenGamingCollective/linux` tag, and check that the release has
   `monolithic.patch`, `monolithic.patch.sig` and `public.key` assets.
2. Replace `fedora/config` with the config of the Bazzite kernel for that
   version, and update `fedora/kernel.spec` from OGC kernel-packages if it has
   changed.
3. Check that each patch in `patches/` still applies, and drop any that have
   been fixed upstream.

## Secure Boot

The kernel modules are signed with an ephemeral key generated at build time,
and the `vmlinuz` is not signed for Secure Boot. Run with Secure Boot disabled,
or enroll a custom key.

This is a difference from Bazzite's kernel, whose `vmlinuz` is signed with
Universal Blue's Secure Boot key after OGC builds it.
