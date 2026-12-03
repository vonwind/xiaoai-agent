# H96 MAX V56 Android 12 firmware analysis

Target firmware:
- Filename: `RK3566_userdebug_H96_Max_V56_12_20221209.1056.img`
- Platform: Rockchip RK3566
- Android: 12
- Version: 20221209.1056
- Official download page: https://www.h96tvbox.com/firmware-download/
- Official Google Drive file: https://drive.google.com/file/d/1Dtz8gbyx7sCCFPp1YKkXQav6ZA9POWTx/view?usp=sharing

## Alternative sources found

1. AndroidTVBox.eu article (same exact firmware version):
   https://androidtvbox.eu/firmware-h96-max-v56-for-rk3566-android-12-tv-box-20221209/
   - Download target: https://mega.nz/file/qmpHQLqI
   - The article identifies it as H96 MAX V56 RK3566 Android 12 update 20221209.
   - The MEGA URL exposed by the article currently has no visible decryption key in the retrieved link, and the web retrieval endpoint cannot open it.

2. NaijaROM mirror listing:
   https://naijarom.com/h96-max-v56
   - Listed archive: `H96_Max_V56_TV_Box_RK3566_221209_12_RBT.zip`
   - Listed size: 1.25 GB
   - Google Drive mirror: https://drive.google.com/file/d/1TKalYmIbliqt9zK0NMBVoNhewXdmLB2o/view?usp=share_link
   - This is a ZIP/RBT package, not the raw IMG named above; it may contain an equivalent flash image, but its contents have not been inspected.

3. Firmware Drive mirror listing:
   https://firmwaredrive.com/index.php?a=downloads&b=file&id=109182
   - Same archive name: `H96_Max_V56_RK3566_221209_12_RBT.zip`
   - Listed size: 1.25 GB
   - Download endpoint: https://firmwaredrive.com/index.php?a=downloads&b=file&c=download&id=109182
   - The download endpoint is not accessible through the current retrieval session and may require account access.

4. China Gadgets Reviews listing:
   https://chinagadgetsreviews.com/download-android-12-new-stock-firmware-for-h96-max-v56-tv-box.html
   - Lists the exact raw IMG filename and 2.35 GB archive/image size.
   - Its Google Drive / Notion links were previously found inaccessible.

## Retrieval status (2026-12-03)

The sources and mirror endpoints have been identified, but **the firmware binary has not yet been downloaded or extracted**. The current execution container has no outbound DNS/network access, and the web retrieval service cannot fetch the large MEGA/Google Drive/Firmware Drive binary. Therefore no SHA-256, package inventory, DTB, DTS, or SATA finding is claimed.

If the 1.25 GB ZIP mirror is obtained, inspect its contents first and verify that it contains the expected V56 2022-12-09 Android 12 image before using it as the analysis input. Do not assume the ZIP and raw IMG downloads are byte-identical.

## Planned inspection

1. Record the downloaded image/archive size and SHA-256.
2. Identify the Rockchip image container format and inspect package metadata.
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
