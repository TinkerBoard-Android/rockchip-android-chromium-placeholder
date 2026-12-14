# Chromium placeholder

A 687-byte, empty apk (`com.tinkerboard.placeholder.chromium`) used only so that the
Android 14 *vendor* build of Tinker Board 3 passes Soong analysis.

`vendor/rockchip/common/apps/Chromium/Android.bp` (an `android_app_import`) requires
`Chromium.apk` to exist, but the real 259 MB apk exceeds GitHub's 100 MB file limit.
In the combined Android 16 build the system image (and the real Chromium) comes from
the Android 16 tree, so this placeholder is not part of the final image.

The Android 14 manifest installs it with `<copyfile>`. If you already have the real apk
at that path, `repo sync` will overwrite it; copy the real one back afterwards if you
need it (see the Chromium.apk Release on `rockchip-android-vendor-rockchip-common-apps`).
