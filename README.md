<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="plusposiible. Kotlin on the phone. Rust on the PC." width="100%">
</picture>

## Now building: [Yap Cam](https://github.com/plusposiible/Yap-Cam)

**Your Android phone, as a Windows webcam, over a USB cable.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-dark.svg">
  <img src="./assets/pipeline-light.svg" alt="Video goes from the Android phone, through USB, to the Rust app on Windows, then to a virtual webcam." width="100%">
</picture>

- **Uses the cable:** the phone app doesn't open a port on your WiFi network.
- **Keeps up:** if the PC falls behind, old frames get dropped so the picture stays current.
- **Recovers:** if the stream drops, the PC app tries again by itself.

**[Get Yap Cam →](https://github.com/plusposiible/Yap-Cam#get-started)**

## Look inside

| Part | Built with | Code |
| :-- | :-- | :-- |
| Phone app | Kotlin, CameraX | [MainActivity.kt](https://github.com/plusposiible/Yap-Cam/blob/main/android-app/app/src/main/java/com/yapcam/app/MainActivity.kt) |
| PC app | Rust | [main.rs](https://github.com/plusposiible/Yap-Cam/blob/main/rust-client/src/main.rs) |
| Virtual webcam link | Rust, softcam | [softcam_ffi.rs](https://github.com/plusposiible/Yap-Cam/blob/main/rust-client/src/softcam_ffi.rs) |
| Automatic builds | GitHub Actions | [workflows](https://github.com/plusposiible/Yap-Cam/tree/main/.github/workflows) |
