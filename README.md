# Lumia 950 (talkman) vendor tree, LineageOS 23.2

Proprietary files for the talkman ROM built from
`PrzemekWolw/android_device_msft_talkman` (branch `lineage-23.2-talkman`).
Listed in `talkman-vendor.mk`; the camera stack is described in
`CAMERA-TALKMAN.md`, the Android 16 blob changes in `README-talkman-a16.md`.

## Firmware shipped in /vendor/firmware

All signed images are the Lumia 950 (MSM8992, `HW_ID 009690E1 0045 0000`) ones
of `Android4Lumia950/firmware-microsoft-talkman`:

- ADSP: `adsp.mdt`, `adsp.b00`-`b04`, `b06`, `b08`-`b15`, split from
  `qcadsp8992.mbn`.
- Venus (video codecs): `venus.mdt`, `venus.b00`-`b04` split from
  `qcvss8994.mbn`, and `venus.mbn`, the unsplit image.
- Modem MBA: `mba.b00`, the payload (offset `0x1000`) of `qcdsp1v28992.mbn`.
- CPE: `cpe.mdt` and `cpe.b*`, from `qccpe8992.mbn`.
- Bluetooth: `nvm_tlv_3.0/3.2.bin`, `rampatch_tlv_3.0/3.2.tlv`.
- Wi-Fi: `qwlan30.bin`, `bdwlan30.bin` and `wlan/qca_cld/WCNSS_qcom_cfg.ini`.
  The two `.bin` files come from the cityman ROM and differ from the files of
  `firmware-microsoft-talkman`.

The split of an `.mbn` is the ELF header and program header table (`b00`), the
hash segment (`b01`) and one `bNN` per program header with data; `.mdt` is
`b00` + `b01`.

The modem image itself is not shipped: the installer writes the Lumia 950
`modem.img` to the modem partition, and the modem loads from there. Per-device
data (MAC addresses, EFS) stays in `persist` and the modem partitions, which
the ROM does not write.

The audio calibration files in `etc/acdbdata/talkman` match the talkman ADSP;
the bullhead ACDB makes the ADSP refuse the audio streams.

## Rear camera tuning (Android 13)

The rear IMX230 uses the angler IMX377 chromatix. Ten of those libraries
(`libchromatix_imx377_common.so` and the `cpp_*` ones) are modified for
talkman ("v4-combo"):

- lens shading: luminance corrected at 75% and colour shading at half, the
  Lumia rule found in the stock Windows camera calibration; full IMX377
  shading gave purple corners and amplified corner noise;
- CPP wavelet denoise: luma noise profile x1.4, chroma x1.6, because the
  IMX230 1.12 um pixels are noisier than the IMX377 ones.

The changes are plain scaling of the existing tables; no Lumia calibration
data is shipped. `CAMERA-TALKMAN.sha256` lists the modified files.

`libmmcamera2_sensor_modules.so` (angler) has one change: the unused `imx258`
entry of its compiled sensor list is renamed `vs6955`, so the daemon loads
the front VS6955 module from the device tree (`camera-sensors/vs6955`).

## Credits

- **Android4Lumia950** (djokcho, EpicLPer, j0sh1x and the community): the
  talkman vendor tree this one is based on (`lineage-18.1-julian`) and
  `Android4Lumia950/firmware-microsoft-talkman`, the source of the signed
  firmware above and of the Bluetooth firmware.
- **Google / Qualcomm**: the angler and bullhead 8.1 blobs (camera daemon
  stack and other vendor libraries).
- **shadowofleaf96** (`shadowofleaf96/android_vendor_msft_talkman`,
  `9e57307`): the talkman ACDB calibration files
  (`etc/acdbdata/talkman/Talkman_*_cal.acdb`).
- **OnePlus / Qualcomm**, via **davigamer987**
  (`davigamer987/vendor_oneplus_oneplus2`, branch `lineage-22.2`, `1abfce3`):
  the MSM8994 `perfd` daemon, `perf-profile1`-`5.conf` and
  `libqti-perfd-client.so` (32 and 64 bit) from the OnePlus 2 (OxygenOS
  6.0.1). The LineageOS 20 OnePlus 2 port by **mukul2259** / **_undead**
  (`mukul2259/experimental_device_oneplus_oneplus2`, `6cdfa90`) uses the same
  blobs with the QTI power HAL. They replace the open-source
  `libqti-perfd-client` stub of the device tree, so power HAL hints and
  thermal-engine profiles reach a real daemon.
- **LineageOS** and **TheMuppets**: reference vendor trees.
- **Lorenzo Giannoccaro** (giannoccarol): reverse engineering of the Lumia
  950 XL Windows camera calibration (DCC) behind the rear lens shading and
  denoise changes, and the colour A/B tests on the phone.
