[繁體中文](README.md) | [English](README.en.md)

# Samsung Exynos 5433: GPU kernel source

This repository contains the **ARM Mali-T760** GPU kernel driver, GPU dynamic voltage and frequency scaling (DVFS), and power-domain code from the unofficial LineageOS 20 (Android 13) port for the Samsung Galaxy Note 4 **SM-N910U (trhpltexx, Exynos 5433)**. The userspace Mali libraries are not included.

**The main port already boots into the LineageOS 20 system on a real SM-N910U.**

This source is open for anyone to use, reference, or port to other models, such as the N910C or other Exynos 5433 devices.

- Main repository: [abcd60108/android_samsung_note4_trhpltexx_lineage-20](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20)
- Companion repository: [android_samsung_note4_trhpltexx_cpu](https://github.com/abcd60108/android_samsung_note4_trhpltexx_cpu)

## Source kernel

| Item | Value |
|---|---|
| Kernel | Linux 3.10.27+, ARM 32-bit, **#59** — used by [r47](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20/releases/tag/v20.0-20261231-trhpltexx-r47) (unchanged from r46) |
| Branch | `los20-n910u-r46` |
| Commit | `b8a642d92fe3f98a49176ea2f8ae82ecc05df8d2` |
| Upstream kernel | [universal5433/android_kernel_samsung_universal5433](https://github.com/universal5433/android_kernel_samsung_universal5433) `lineage-18.1` (`f82aa9085561a94894caabfe57de1f521f12f3b0`) + changes for this port |

Kernel files retain their original directory paths and are identical to the commit above.

## Contents

| Path | Contents |
|---|---|
| `drivers/gpu/arm/t7xx/r22p0/` | The Mali Midgard r22p0 driver built into #59, including its Kconfig, Kbuild, and Makefile files. platform/exynos/ handles Exynos DVFS, power, and thermal control. |
| `drivers/gpu/arm/Kbuild`, `drivers/gpu/arm/Kconfig`, `drivers/gpu/arm/t7xx/Kconfig`, `drivers/gpu/Makefile` | Parent build and configuration files. |
| `arch/arm/mach-exynos/` | GPU power domain pd-g3d, PMU, ASV voltage calibration, BTS, and related headers. |
| `drivers/clk/samsung/`, `drivers/devfreq/`, `drivers/regulator/`, `drivers/thermal/` | Exynos 5433 clocks, bus DVFS, S2MPS13 regulator, and thermal control. |
| `include/`, `kernel/trace/` | Related headers and GPU tracing events. |
| `arch/arm/boot/dts/exynos5433.dtsi` | Exynos 5433 device tree, including CPU and GPU nodes. |
| `configs/gpu.fragment` | Relevant options extracted from the configuration actually used to build #59. |
| `arch/arm/configs/lineage_trhpltexx_defconfig` | The complete original defconfig from the #59 source, including settings for other components. |
| `patches/` | Cumulative changes relative to the base kernel, for reviewing differences. If you copy the files directly, do not also apply the main patch. |
| `COPYING`, `SHA256SUMS` | GPL-2.0 license and file checksums. |

Other Mali driver versions in the upstream kernel (such as t6xx, midgard, and the other t7xx versions) are not included. The parent Kconfig files still refer to them, so keep those directories in the target kernel.

## Included TEST ONLY changes

The following changes are marked **TEST ONLY**.

| Marker | Version | Purpose |
|---|---|---|
| R29PD | r29 | Keeps most Exynos power domains, including the GPU's pd-g3d, powered during runtime to avoid bus problems when switching power and clocks. |
| R39PDCAM / R43PDMFC / R45GSC | r39 / r43 / r45 | The shared arch/arm/mach-exynos/pm_domains.c also contains exceptions that restore stock runtime power switching for the camera, MFC, and GScaler power domains. The GPU domain remains powered. |

The Mali driver itself is the same as in upstream lineage-18.1. The earlier R24GPU change, which kept the GPU awake for 120 seconds after boot, was reverted in r25 and is not present in #59.

## Integration and build

This is not a standalone kernel. Use the upstream lineage-18.1 tree above or a compatible full Exynos 5433 kernel tree. Back up or commit changes in the target kernel before copying.

**1. Copy the kernel files and review the differences.** These commands leave the target defconfig unchanged:

```bash
SRC=/path/to/android_samsung_note4_trhpltexx_gpu
K=/path/to/kernel/samsung/universal5433
O=/path/to/kernel-out

tar -C "$SRC" --exclude='arch/arm/configs/lineage_trhpltexx_defconfig' -cf - arch drivers include kernel | tar -C "$K" -xf -
cd "$K"
git status --short
git diff
```

Make sure the target device tree has an `arm,mali` node connected to the appropriate clocks, regulators, and power domain. Alternatively, instead of copying files, apply `patches/0001-gpu-changes-from-lineage-18.1.patch` to the upstream base.

**2. Configure and build.** #59 was built with 32-bit ARM GCC 4.9. For other models, replace `lineage_trhpltexx_defconfig` with your own defconfig:

```bash
export ARCH=arm SUBARCH=arm CROSS_COMPILE=arm-linux-androideabi-
mkdir -p "$O"
make -C "$K" O="$O" lineage_trhpltexx_defconfig
ARCH=arm "$K/scripts/kconfig/merge_config.sh" -m -O "$O" "$O/.config" "$SRC/configs/gpu.fragment"
make -C "$K" O="$O" oldconfig </dev/null
make -C "$K" O="$O" -j"$(nproc)" zImage
```

The output is `$O/arch/arm/boot/zImage`. Build device tree blobs using the target kernel's existing procedure. To use the full original #59 configuration, you can first copy `arch/arm/configs/lineage_trhpltexx_defconfig` as well.

Kernel files shared by the CPU and GPU repositories are identical, so both can be integrated together.

## Disabling the big cores

These switches belong to the R46CPU feature in the [CPU repository](https://github.com/abcd60108/android_samsung_note4_trhpltexx_cpu). They affect only the CPU big cores, not the GPU.

**Using the system property (takes effect immediately and persists across reboots):** Run `adb root`, then:

```sh
adb shell setprop persist.vendor.n910u.r46_big_cores 0
```

**Using a TWRP flag file:** Mount Data in TWRP, run the following, and reboot. This flag takes precedence over the system property.

```sh
mkdir -p /data/vendor/n910u && touch /data/vendor/n910u/r46_disable_big_cores
```

**To re-enable:** Remove `/data/vendor/n910u/r46_disable_big_cores` and reset the property:

```sh
adb shell setprop persist.vendor.n910u.r46_big_cores 1
```

Then reboot, or write to `/sys/module/cpu/parameters/r46_big_cores` as root on the running system (1 enables, 0 disables).

## License

The kernel source is provided under the GNU General Public License version 2 (GPL-2.0); see [COPYING](COPYING). Original copyright and license notices are preserved in each file; where an individual file specifies different terms, those terms apply to that file.
