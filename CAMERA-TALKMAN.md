# Talkman camera blobs

The Lumia 950 (MSM8992) has VFE 4.4. The camera stack is the Nexus 6P (angler)
`mm-qcamera-daemon` set with the Nexus 5X (bullhead, MSM8992) ISP modules,
because the angler ISP modules (VFE 4.6) fault on VFE 4.4 and give a green
picture.

| Part | Files |
|---|---|
| Daemon and common modules | angler `mm-qcamera-daemon`, `libmmcamera2_*`, JPEG/QOMX, from `angler-opm7.181205.001-factory-b75ce068.zip` (SHA-256 `b75ce068f23a0e793805f80fccbc081eca52861ef5eb080c47f502de4c3f9713`) |
| ISP | bullhead `libmmcamera2_isp_modules.so` and `libmmcamera_isp_*` (22 files) |
| Rear IMX230 | `libmmcamera_imx230.so` (mount angle 90), `libchromatix_imx230_*` (the 10 cityman tuning libraries; the IMX377 copies give a pink preview), `libactuator_cityman*.so` (autofocus), `libflash_hill.so` (Hill flash) |
| Front VS6955 | `libmmcamera_vs6955.so` (mount angle 270 at file offset `0x2da4`, the front image is otherwise upside down), `libchromatix_vs6955_*` |
| Iris camera (ck71ir) | `libmmcamera_ck71ir.so` is built from the device tree (`TALKMAN_CAMERA_IRIS=true`). The daemon sensor list in `libmmcamera2_sensor_modules.so` is `imx230, vs6955, ck71ir` |

`liboemcamera.so` is the angler file; the Android 16 blob changes are in
`README-talkman-a16.md`. Per-file hashes of the camera files are in
`CAMERA-TALKMAN.sha256`.

Verified on a Lumia 950 (2026-12-06): rear and front camera in the stock
camera, Open Camera and Arco, flash and flashlight, upright images, three
camera ids with the iris camera as the third.
