<p align="center"><img src="assets/demo.gif" alt="Personal DICOM Viewer demo" width="960"></p>

# Personal DICOM Viewer

**Advanced imaging. No subscription. No license fees.**

Personal DICOM Viewer is a free DICOM viewer built by a radiologist, for radiologists. Open studies quickly, review them in multiplanar and 3D views, measure what matters, and keep working offline on an ordinary computer.

> **Current version: 2.1.1 (Windows) / 2.0.2 (Android)** — see [Releases](../../releases) to download the Windows installer and the Android app.

## Why radiologists use it

- **Free, completely** — no subscription, no license fee, and no payment to unlock core features.
- **Works offline** — your studies stay on your machine.
- **Light on ordinary hardware** — performance profiles let you balance speed and rendering quality.
- **Made for daily reporting work** — fast navigation, saved measurements, key images, and anonymized exports for teaching and sharing.

## Highlights

- Open studies from files, folders, ZIP archives, CD/DVD, and PACS (DIMSE and DICOMweb), with a local patient/study/series database.
- Axial, coronal, and sagittal MPR, including thick-slab MIP, MinIP, and average reconstructions.
- Interactive 3D volume rendering with 11 clinical CT presets (bone, CTA/angio, lung, soft tissue, colon, airway, and more), opacity and cropping controls, GPU rendering with CPU fallback.
- Bidirectional MPR ↔ 3D synchronization on real anatomical coordinates — pick a point in 3D and land on the matching slices.
- Professional measurements: distance, angle, Cobb angle, ROI, probe, plus specialty tools — leg length discrepancy (LLD), HKA bowing, Böhler's angle, cardiothoracic ratio (CTR), stenosis %, and ellipsoid volume.
- Spine and rib auto-numbering stamp, prior-study comparison with stack-sync offset lock.
- Key images (Ctrl+K) saved per study, with batch export as anonymized PNGs that keep measurement overlays and strip patient tags.
- First-run quick-start and shortcuts guide (F1), dark/light workspace.

## Download

Get the latest Windows installer and Android app from the [Releases](../../releases) page.

The Windows app is also available on the Microsoft Store:

[![Get it on Microsoft Store](https://get.microsoft.com/images/en-us%20dark.svg)](https://apps.microsoft.com/detail/9PB870MZ8S5P)

### Windows

1. Download `DICOMViewer-<version>-setup.exe` from the latest release.
2. Run the installer (Windows 10/11, 64-bit). The required Visual C++ runtime is bundled, so it works on a clean machine.
3. If Windows SmartScreen appears, choose **More info → Run anyway**. This is expected for new independent software that is not yet code-signed with a commercial certificate.

### Android

1. Download the APK from the latest release.
2. Open it on your phone and allow installation from your browser/files app when Android asks.

## Verify your download

Each release lists the SHA-256 checksum of its files. On Windows you can check a file with:

```powershell
Get-FileHash .\DICOMViewer-<version>-setup.exe -Algorithm SHA256
```

## Feedback

Found a bug or have a feature request? Open an [issue](../../issues) — screenshots help, but please cover any patient identifiers before sharing.

## Disclaimer

Personal DICOM Viewer is provided for personal, educational, and research use. It is **not a certified medical device** and is not a substitute for a certified diagnostic workstation. Clinical decisions remain the responsibility of the treating physician.

---

Built by **Hassan Eldahrawi**, diagnostic radiologist.
