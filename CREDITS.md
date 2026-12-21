# Credits & Attribution

Master attribution log for all **Samsung Galaxy F14 5G (`m14x` / `SM-E146B`)** repositories maintained under [`n3ptune-plan3t`](https://github.com/n3ptune-plan3t). Kept in one place so credits stay in sync across `lineage-23.2` (Android 16) and `lineage-24.0` (Android 17).

## Base Trees & Upstream Maintainers
- **[`goofyshwetank`](https://github.com/goofyshwetank)** — Primary fork base for `android_device_samsung_m14x_fork`, `android_device_samsung_s5e8535-common`, `android_kernel_samsung_s5e8_fork535`, `android_vendor_samsung_m14x`, `android_device_samsung_slsi_sepolicy`, `ims` (`PhhIms`), and Exynos graphics/config repos.
- **[`devhunter1`](https://github.com/devhunter1)** — Common `s5e8535` Android 16/17 bring-up (`android_device_samsung_s5e8535-common`, `android_vendor_samsung_s5e8535-common`, `android_hardware_samsung_slsi-linaro_exynos`, `android_device_samsung_slsi_sepolicy`).
- **[`mrpankaj24`](https://github.com/mrpankaj24)** — Multilib Android 16 `android_vendor_samsung_s5e8535-common` (`lineage-23.2-binary_g`) base.
- **[`ExtremeXT`](https://github.com/ExtremeXT)** & **Majaahh** — Co-authors of the `libvkmanager_vendor` and `libengmode_client` shims ported from `devhunter1/android_device_samsung_s5e8535-common`.
- **[LineageOS](https://github.com/LineageOS)** — Base framework, `android_hardware_samsung`, `exynos5`, `sgpu`, `interfaces`, `openmax`, `codec2`, `libbt`, and `scsc_wifibt` HALs.
- **[crDroid Android](https://github.com/crdroidandroid)** — ROM source (`16.0` / crDroid 12.14).
- **[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)** — Optional kernel-level root integration (`legacy` branch).
- **[`amikhasenko/rnnoise`](https://github.com/amikhasenko/rnnoise)** & **[`ewan-xu/AEC3`](https://github.com/ewan-xu/AEC3)** — Audio submodules used by `PhhIms`.

## Ported / Cherry-Picked Changes by Repository

### `android_device_samsung_s5e8535-common`
| Commit(s) | Branch | Change | Source / Credit |
| :--- | :--- | :--- | :--- |
| `b8f0453` / `017ec35` | `lineage-23.2`, `lineage-24.0` | Shim `libvkmanager_vendor` and `libengmode_client` | `devhunter1/android_device_samsung_s5e8535-common` (`5cb1e65f`, `ac932c9f`) — co-authored by ExtremeXT & Majaahh |
| `bab2094` | `lineage-24.0` | Remove composer 2.4 from VINTF | `devhunter1/android_device_samsung_s5e8535-common` (`198df608`) |
| `bab2094` | `lineage-24.0` | Add `gralloc4` Soong namespace | `devhunter1/android_device_samsung_s5e8535-common` (`80f7cbc5`) |
| `bab2094` | `lineage-24.0` | Enable `SkiaVk` RenderEngine, GPU profiler support, and `gs201` vsync durations | `devhunter1/android_device_samsung_s5e8535-common` (`e2b48fc6`, `5262dc2b`, `08e39338`) |
| `bab2094` | `lineage-24.0` | Switch `lineage-24.0` to 64-bit only | `devhunter1/android_device_samsung_s5e8535-common` (`03e94996`) |
| `bab2094` | `lineage-24.0` | `libsec-ril` SMSC formatting shim | `devhunter1/android_device_samsung_s5e8535-common` (`86599933`, `660b6f5d`) |
| `483005e` | `lineage-24.0` | Duplicate `/dev/goodix_fp` sepolicy cleanup, common `wpa_supplicant.conf`, `libssl-v33` | `devhunter1/android_device_samsung_s5e8535-common` (`ddeb65b3`, `b929ae02`, `391147fb`) |
| `e3a3c44` / `29081f1` | `lineage-23.2`, `lineage-24.0` | Add `vendor.samsung.hardware.thermal@1.0::ISehThermal/default` to FCM | Local build fix |
| `763ad31` / `01c2898` | `lineage-23.2`, `lineage-24.0` | Add missing HyPer stubs (`hyper_acquire`, `hyper_setProcName`, `hyper_getSupportedFrequency`) to `libhypervintf` | Local build fix |
| `4eabd1c`, `824c9f1` / `aaa2cd9` | `lineage-23.2`, `lineage-24.0` | Switch to stock Samsung thermal HAL (`ISehThermal`) and SELinux rules; drop duplicate `vendor_thermal_prop` | `devhunter1/android_device_samsung_s5e8535-common` (`1c059683`) + local sepolicy fix |
| `ea520dd`, `90f864c`, `07b6a09`, `be7d0c0`, `3b59bbd`, `25d614a`, `aa6ca4c` | `lineage-23.2`, `lineage-24.0` | Touch recovery, powerhint cleanup, 4 GB RAM / 3 GB ZRAM / MGLRU tuning, Wi-Fi country, codec2, secradio permissions | `goofyshwetank/android_device_samsung_s5e8535-common` |

### `android_vendor_samsung_m14x`
- Base blobs and patches (`c2ff486`, `1824825`, `3de1fca`, `b120f00`, `fc39401`, etc.): **`goofyshwetank/android_vendor_samsung_m14x`**.
- `768c6ee` (`lineage-23.2`): Drop duplicate `vendor.samsung.hardware.thermal@1.0` (provided by `vendor/samsung/s5e8535-common`) and switch `libswdap` to 64-bit.
- `fb71882`, `71f683f` (`lineage-23.2`): Update TEE trustlets, KeyMint, RIL, and `vendor/build.prop` to stock `E146BXXSEDZI1` (Binary `E`).
- `8e49df9` (`lineage-23.2`): Restore 32-bit `libswdap` (`compile_multilib: "both"`) for multilib `vendor/samsung/s5e8535-common`.

### `android_vendor_samsung_s5e8535-common`
- `353b526` (`lineage-23.2`, `lineage-23.2-edzi1`): Multilib Android 16 base from **`mrpankaj24/android_vendor_samsung_s5e8535-common`** (`lineage-23.2-binary_g`), updated with stock `E146BXXSEDZI1` (Binary `E`) RIL/KeyMint binaries and stock Samsung thermal HAL.
- `f7f954f` (`lineage-24.0`): 64-bit Android 17 base from **`devhunter1/android_vendor_samsung_s5e8535-common`** (`lineage-24.0`, `4db7b44`), updated with stock `E146BXXSEDZI1` (Binary `E`) KeyMint, RIL (`libsec-ril-impl`), TEE, and Widevine binaries.

### `android_hardware_samsung_slsi-linaro_exynos`
- Forked from **`devhunter1/android_hardware_samsung_slsi-linaro_exynos`** (upstream LineageOS).
- `63e9d0c` (`lineage-23.2`) / `d2f08ec` (`lineage-24.0`): Pin `audiohal_comv1` and `libaudioproxy` to `compile_multilib: "64"`.
- `4740d19` (`lineage-23.2`): Revert `63e9d0c` to restore multilib `audiohal_comv1` and `libaudioproxy`.

### `android_kernel_samsung_s5e8_fork535`
- Base kernel tree and KernelSU-Next v3.4.2 manual hooks (`e706ff4`, `027606a`, `3da9d22`): **`goofyshwetank/android_kernel_samsung_s5e8_fork535`**.
- `e575428` (`lineage-23.2`): Enable `CAMERA_MMW_E14X` and disable NFC for F14 5G.

### `ims` (`PhhIms`)
- Base IMS implementation: **`goofyshwetank/ims`** (upstream `PhhIms`).
- `test-conference` branch (`aff88a8`): Jio `tel:` URI `Refer-To` handling, sequential `REFER`, audio thread settle delay, conference timeout watchdog, RFC 4575 partial `conference-info` merging, and standalone CI tests.

### `android_device_samsung_m14x_fork`
- Base tree & BandPref (`4dfdde0`, `67c43c2`, `b589e67`, `39c0d15`, `764933b`): **`goofyshwetank/android_device_samsung_m14x_fork`**.
- `9728d36`, `f621216`, `99f738e`, `291c19e`, `e06825e`, `973087d`: F14 5G NFC/codec/cutout cleanups, RRO conversion (`lineage-24.0`), CI validation workflow, and complete `crdroid.dependencies`.

## Maintenance Note
When cherry-picking or porting new fixes into any of these repos, preserve original `SPDX-License-Identifier` headers and git `Author:` / `Co-authored-by:` trailers, then add a row to this file.
