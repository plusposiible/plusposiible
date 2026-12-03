<img src="./assets/banner-v3.svg" alt="plusposiible. Professional audio and video software." width="100%">

<br>

<img src="./assets/oxide-studio-v3.svg" alt="Oxide Studio, a digital audio workstation. Concept artwork of multitrack waveforms." width="100%">

### Oxide Studio

**A professional digital audio workstation, designed to compete with Pro Tools.**

Status: in development. Artwork shown is a concept, not the product interface.

<br>

### [Yap Cam](https://github.com/plusposiible/Yap-Cam)

A wired video pipeline that presents an Android camera as a Windows webcam.

<a href="https://github.com/plusposiible/Yap-Cam"><img src="./assets/yap-cam-v3.svg" alt="Yap Cam signal flow: CameraX on Android, over USB, to a Rust client on Windows, to a DirectShow virtual camera." width="75%"></a>

<details>
<summary>Technical overview</summary>

| Stage | Implementation |
| :-- | :-- |
| Capture | Kotlin, CameraX |
| Transport | Length-prefixed JPEG frames over an ADB tunnel |
| Processing | Rust decode, scaling and BGR24 conversion |
| Output | DirectShow virtual camera via softcam |
| Delivery | Automated Android and Windows builds with GitHub Actions |

</details>

[Installation](https://github.com/plusposiible/Yap-Cam#get-started) &nbsp;·&nbsp; [Android source](https://github.com/plusposiible/Yap-Cam/tree/main/android-app) &nbsp;·&nbsp; [Windows source](https://github.com/plusposiible/Yap-Cam/tree/main/rust-client)
