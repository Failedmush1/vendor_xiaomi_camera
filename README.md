# proprietary_vendor_xiaomi_camera

Prebuilt stock MIUI Camera to include in custom ROM builds.

Extracted from renoir MIUI package (refer proprietary-files.txt for version).

### Supported devices
* Xiaomi Mi 11 5G (renoir)

### How to use?

1. Clone this repo to `vendor/xiaomi/camera`

2. Inherit it from `device.mk` in device tree:

```
# Camera
$(call inherit-product-if-exists, vendor/xiaomi/camera/miuicamera.mk)
```

3. Set `ro.product.mod_device` according to stock, and `ro.miui.notch=1` if the device has a display cutout, for example:

```
PRODUCT_SYSTEM_PROPERTIES += \
    ro.miui.notch=1 \
    ro.product.mod_device=renoir_global
```

### Known Issues & WIP Status (Branch: `renoir-6.6-renoir` / `leica-6.6-renoir`)

* **Status: Work In Progress (WIP)**
* **What Works:**
  * Photo capture, 64MP Ultra-HD mode, Leica Authentic/Vibrant profiles, multi-camera switching (Main, Ultra-wide, Macro).
  * App packaging, presigned integration, and Android 17 C++ shims.
* **Known Limitations / Not Working Yet:**
  * **Video Recording:** MediaRecorder fails during `prepare()` due to Android 17 AudioTrack minimum buffer sizing and proprietary camcorder audio stream routing (`mAudioSource=5`). Video recording can trigger audio HAL deadlocks/system silence.
  * Do not use for production daily-driver builds until the video encoder pipeline and audio HAL bindings are fully resolved.
  * For stable production builds on Android 17, use branch `Renoir-17.0` instead.
