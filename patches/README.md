# tishy patches

These patches are applied in `fedora/kernel.spec`, in order, on top of the OGC
`monolithic.patch`. Each one is an upstream commit, exported with `git
format-patch`, so its description and trailers say where it came from.

## 0001-drm-amd-display-Abort-DPMS-ON-when-enabling-the-link-fails.patch

Upstream commit `9591e72587ce` in AMD's `amd-staging-drm-next` branch
(https://gitlab.freedesktop.org/agd5f/linux), which fixes
[drm/amd#6047](https://gitlab.freedesktop.org/drm/amd/-/work_items/6047).

It fixes an amdgpu regression in Linux 7.3 where an MST display stays dark
after it wakes from sleep. The Samsung Odyssey Neo G9 57" is driven as MST,
and its first link training after waking up often fails. On 7.2, amdgpu
recovered from this and the monitor came back. Commit `843049bac7c0` ("Split
DPMS ON into parts", in 7.3) made the driver go on to allocate an MST payload
on the disabled link, and the leaked time slots keep the monitor dark until
reboot.

The commit has `Cc: stable@vger.kernel.org # 7.3`, so it should reach a 7.3.y
stable release, and from there OGC and Bazzite. Once Bazzite ships a kernel
that has it, drop this patch, and tishy can go back to Bazzite's own kernel.
