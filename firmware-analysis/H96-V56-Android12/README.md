# H96 MAX V56 Android 12 firmware analysis

Target firmware:
- Filename: `RK3566_userdebug_H96_Max_V56_12_20221209.1056.img`
- Platform: Rockchip RK3566
- Android: 12
- Official download page: https://www.h96tvbox.com/firmware-download/
- Official Google Drive file: https://drive.google.com/file/d/1Dtz8gbyx7sCCFPp1YKkXQav6ZA9POWTx/view?usp=sharing

## Analysis status

Workspace created. The firmware binary has **not** yet been downloaded or extracted in this environment. No claim is made here that SATA is enabled or disabled in this exact image.

## Planned inspection

1. Record the downloaded image size and SHA-256.
2. Identify the Rockchip image container format and inspect its package metadata.
3. Extract `boot.img`, `dtbo.img`, `parameter.txt`, loader and other partition images where present.
4. Extract DTB(s) from the boot image and decompile them to DTS.
5. Inspect SATA controller, PHY, clocks, resets, regulators, GPIOs, pinctrl and PCIe/SATA muxing.
6. Compare with the Jianpian box's original DTB/DTS when that original firmware is available.
7. Document whether the V56 Android 12 device tree enables SATA and whether a safe device-tree port appears feasible.

## Important

Do not flash this firmware to the Jianpian box based only on SoC similarity. The board-level SATA wiring and device-tree configuration must be verified first.

## Expected artifact layout

- `firmware-info.txt` — image metadata and checksum
- `extracted/` — selected extracted metadata and device-tree artifacts (not the full firmware image)
- `dts/` — decompiled device-tree source
- `reports/sata-analysis.md` — SATA findings and evidence
- `comparison/` — comparison against the original Jianpian device tree
