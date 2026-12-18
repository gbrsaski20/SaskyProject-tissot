# SaskyProject v1.0 — OneUI 5.1 Port for Xiaomi Mi A1 (tissot)

OneUI 5.1 (Android 13) port from Samsung Galaxy A32 (SM-A325F, base `A325FXXS4DWD4`) for **Xiaomi Mi A1 (tissot, MSM8953)**.

**By:** [@saskyproject](https://github.com/gbrsaski20) (`gbrsaski20`)

## Download
Download the flashable zip from the **Releases** page:

- `SaskyProject_v1.0_OneUI5.1_tissot_20261218.zip`
- Size: 2,010,360,781 bytes (~1.87 GiB)
- SHA-256: `8c4014a68ea6e74c46f735a31de266daf97a701fa9ead681f0a26d25f7933c2b`
- MD5: `d923f009ead46242a2924199bd0dde4c`

## Changelogs
- Initial release — OneUI 5.1 (Android 13) port for Mi A1 (tissot)
- Fixed dual-SIM RIL: signal, calls, mobile data, ICC type
- Fingerprint & Face Unlock working
- GApps included (Play Store / GMS / GSF)
- Disabled STK boot promo popup on SIM 2 (Tri/Planet3)
- Lockscreen clock fixed with original AODService 8.0.77 + Dressroom 2.4.95.5
- Lock screen editor ("UBAH") fixed — opens Dressroom editor
- AOD stabilized on LCD (DozeScreenState patch, no more DOZE_SUSPEND flicker)
- Double-tap to wake (DT2W) enabled via lightweight daemon
- Rebranded to saskyproject; About phone shows Mi A1 model + original A32 build number
- Battery capacity fixed to 3080 mAh
- Torch tile & battery charging icon fixed
- Optimized background daemons for lower CPU/battery usage

## How to Flash (TWRP)

**Requirements:**
- Bootloader unlocked
- TWRP installed on Mi A1 (tissot)
- System partition already repartitioned to 4 GB (for fresh install from stock/other ROM)
- Battery > 50%, backup your data first

**Steps:**
1. Download the ROM zip, save it to Internal Storage / SD Card
2. Reboot to TWRP
3. (Recommended) Backup Boot, System, Vendor
4. Wipe → Advanced Wipe → check Dalvik/ART Cache, Cache, Data, System, Vendor
   ⚠️ Do **not** wipe Internal Storage if the zip is stored there
5. Install → select the SaskyProject zip → Swipe to confirm flash
6. Wait until finished, then Reboot → System
7. First boot takes 5–15 minutes (dexopt) — do not interrupt
8. Finish setup wizard — GApps are included, no need to flash GApps again
9. Check DT2W in Settings → Lock screen → Double tap to turn on screen (enabled by default on fresh data)

> The zip does **not** format `/data` automatically. For a clean install from another ROM, you must Wipe/Format Data manually as in step 4.

## Bugs / Limitations
- AOD on LCD keeps panel + backlight active → higher battery drain; use Tap to show if needed
- Samsung Knox / Secure Folder / Samsung Pay unavailable (hardware/security limitation)

## Credits
- Base firmware: Samsung Galaxy A32 (SM-A325F) OneUI 5.1 — `A325FXXS4DWD4`
- Port, patches & optimization: saskyproject
