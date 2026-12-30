[繁體中文](README.md) | [English](README.en.md)

# Samsung Exynos 5433: GPU 核心原始碼

這裡收錄 Samsung Galaxy Note 4 **SM-N910U（trhpltexx，Exynos 5433）** 非官方 LineageOS 20（Android 13）移植版的 **ARM Mali-T760** GPU 核心驅動程式、GPU 動態電壓與頻率調整（DVFS）及電源域程式碼。使用者空間的 Mali 函式庫不在此儲存庫內。

**主移植版已可在 SM-N910U 實機開機進入 LineageOS 20 系統。**

這些原始碼開放給任何人使用、參考或移植到其他機型，例如 N910C 或其他 Exynos 5433 裝置。

- 主儲存庫：[abcd60108/android_samsung_note4_trhpltexx_lineage-20](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20)
- 另一個相關儲存庫：[android_samsung_note4_trhpltexx_cpu](https://github.com/abcd60108/android_samsung_note4_trhpltexx_cpu)

## 來源核心

| 項目 | 內容 |
|---|---|
| 核心 | Linux 3.10.27+, ARM 32-bit, **#59** — [r47](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20/releases/tag/v20.0-20261231-trhpltexx-r47) 使用的核心（與 r46 相同） |
| 分支 | `los20-n910u-r46` |
| Commit | `b8a642d92fe3f98a49176ea2f8ae82ecc05df8d2` |
| 上游核心 | [universal5433/android_kernel_samsung_universal5433](https://github.com/universal5433/android_kernel_samsung_universal5433) `lineage-18.1` (`f82aa9085561a94894caabfe57de1f521f12f3b0`) + 本移植版的變更 |

核心檔案皆保持原本的目錄路徑，內容與上述 commit 完全相同。

## 內容

| 路徑 | 內容 |
|---|---|
| `drivers/gpu/arm/t7xx/r22p0/` | #59 實際編譯的 Mali Midgard r22p0 驅動程式，內含 Kconfig、Kbuild 與 Makefile。platform/exynos/ 負責 Exynos 的 DVFS、電源及溫度控制。 |
| `drivers/gpu/arm/Kbuild`, `drivers/gpu/arm/Kconfig`, `drivers/gpu/arm/t7xx/Kconfig`, `drivers/gpu/Makefile` | 上層建置與設定檔。 |
| `arch/arm/mach-exynos/` | GPU 電源域 pd-g3d、PMU、ASV 電壓校正、BTS 及相關標頭檔。 |
| `drivers/clk/samsung/`, `drivers/devfreq/`, `drivers/regulator/`, `drivers/thermal/` | Exynos 5433 時脈、匯流排 DVFS、S2MPS13 電源穩壓器及溫度控制。 |
| `include/`, `kernel/trace/` | 相關標頭檔與 GPU 追蹤事件。 |
| `arch/arm/boot/dts/exynos5433.dtsi` | Exynos 5433 的裝置樹，包含 CPU 與 GPU 節點。 |
| `configs/gpu.fragment` | 從 #59 實際編譯設定擷取的相關選項。 |
| `arch/arm/configs/lineage_trhpltexx_defconfig` | #59 來源中的完整原始 defconfig，包含其他元件的設定。 |
| `patches/` | 相對基礎核心的累積變更，方便查看差異。直接複製檔案後，不需要再套用主補丁。 |
| `COPYING`, `SHA256SUMS` | GPL-2.0 授權條款與檔案校驗碼。 |

上游核心中其他版本的 Mali 驅動程式（如 t6xx、midgard 及其他 t7xx 版本）未收錄；上層 Kconfig 仍會引用它們，請保留目標核心原有的目錄。

## 包含的 TEST ONLY 變更

以下變更標示為 **TEST ONLY（僅供測試）**。

| 標記 | 版本 | 作用 |
|---|---|---|
| R29PD | r29 | 執行階段不關閉大多數 Exynos 電源域，包括 GPU 使用的 pd-g3d，以減少電源與時脈切換造成的匯流排問題。 |
| R39PDCAM / R43PDMFC / R45GSC | r39 / r43 / r45 | 共用的 arch/arm/mach-exynos/pm_domains.c 也包含其他裝置的例外：相機、MFC 及 GScaler 電源域恢復原本的執行階段電源開關。GPU 電源域仍維持常開。 |

Mali 驅動程式本身與上游 lineage-18.1 相同。r24 曾加入開機後讓 GPU 保持喚醒 120 秒的 R24GPU，該變更已在 r25 撤回，#59 不含此功能。

## 整合與編譯

這不是可以獨立編譯的完整核心。請使用上述上游 lineage-18.1 或相容的完整 Exynos 5433 核心樹。複製前請先備份或提交目標核心的變更。

**1. 複製核心檔案並檢查差異。** 以下指令不會覆蓋目標的 defconfig：

```bash
SRC=/path/to/android_samsung_note4_trhpltexx_gpu
K=/path/to/kernel/samsung/universal5433
O=/path/to/kernel-out

tar -C "$SRC" --exclude='arch/arm/configs/lineage_trhpltexx_defconfig' -cf - arch drivers include kernel | tar -C "$K" -xf -
cd "$K"
git status --short
git diff
```

請確認目標裝置樹有 `arm,mali` 節點，並連接到正確的時脈、電源與電源域。也可以在上游基礎核心上改用 `patches/0001-gpu-changes-from-lineage-18.1.patch`，只套用變更而不複製檔案。

**2. 設定並編譯。** #59 使用 ARM 32 位元 GCC 4.9。其他機型請把 `lineage_trhpltexx_defconfig` 換成自己的 defconfig：

```bash
export ARCH=arm SUBARCH=arm CROSS_COMPILE=arm-linux-androideabi-
mkdir -p "$O"
make -C "$K" O="$O" lineage_trhpltexx_defconfig
ARCH=arm "$K/scripts/kconfig/merge_config.sh" -m -O "$O" "$O/.config" "$SRC/configs/gpu.fragment"
make -C "$K" O="$O" oldconfig </dev/null
make -C "$K" O="$O" -j"$(nproc)" zImage
```

輸出為 `$O/arch/arm/boot/zImage`。DTB 請依目標核心原有的方式產生。若要完整使用 #59 的原始設定，可先將 `arch/arm/configs/lineage_trhpltexx_defconfig` 一併複製過去。

CPU 與 GPU 兩個儲存庫共有的核心檔案內容相同，可以一起整合。

## 關閉大核心

以下開關屬於 [CPU 儲存庫](https://github.com/abcd60108/android_samsung_note4_trhpltexx_cpu) 的 R46CPU 功能，只影響 CPU 大核心，不影響 GPU。

**使用系統屬性（立即生效，重新開機後仍有效）：** 先執行 `adb root`，再執行：

```sh
adb shell setprop persist.vendor.n910u.r46_big_cores 0
```

**使用 TWRP 標記檔：** 先在 TWRP 掛載 Data，執行後重新開機。此標記檔優先於系統屬性。

```sh
mkdir -p /data/vendor/n910u && touch /data/vendor/n910u/r46_disable_big_cores
```

**重新啟用：** 移除 `/data/vendor/n910u/r46_disable_big_cores`，並將屬性設回：

```sh
adb shell setprop persist.vendor.n910u.r46_big_cores 1
```

然後重新開機，或在系統執行中以 root 寫入 `/sys/module/cpu/parameters/r46_big_cores`（1 啟用、0 關閉）。

## 授權

核心原始碼依 GNU 通用公共授權條款第 2 版（GPL-2.0）提供，見 [COPYING](COPYING)。各檔案原有的著作權與授權聲明均予保留；若個別檔案標示不同條款，以該檔案的聲明為準。
