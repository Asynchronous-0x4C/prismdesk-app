# PrismDesk

**The second monitor you already own.**

PrismDesk turns an Android tablet or phone into a wireless display for your
Windows PC — with pen pressure, with HDR in the paid edition, and with numbers that
say how they were measured. It installs a real virtual display driver, so Windows
sees a genuine extra monitor with its own resolution, not a mirrored window you
have to arrange around.

Windows 11 · Android 8.0+ · free edition with no account and no time limit · Pro
is a one-time purchase, no subscription · your screen stays on your own network.

[Website](https://prismdesk.app) · [Documentation](docs/README.md) ·
[Troubleshooting](docs/troubleshooting.md) ·
[Discussions](https://github.com/Asynchronous-0x4C/prismdesk-app/discussions) · [Report a bug](https://github.com/Asynchronous-0x4C/prismdesk-app/issues/new/choose)

![A Windows laptop running the PrismDesk host, with an Android tablet next to it working as a second monitor](docs/img/hero.png)

---

## Download

| | |
|---|---|
| **Windows host** | [PrismDesk for Windows](https://github.com/Asynchronous-0x4C/prismdesk-app/releases/latest/download/PrismDesk-Setup.exe) — signed installer, 1.4.0 |
| **Android app** | [PrismDesk on Google Play](https://play.google.com/store/apps/details?id=com.prismdesk.client) |
| **Windows client** (a second PC as the screen) | `PrismDesk-Client-1.4.0-setup.exe` on the [1.4.0 release](https://github.com/Asynchronous-0x4C/prismdesk-app/releases/tag/v1.4.0) |
| **Checksums** | [SHA256SUMS.txt](https://github.com/Asynchronous-0x4C/prismdesk-app/releases/latest) |

All releases and release notes: [https://github.com/Asynchronous-0x4C/prismdesk-app/releases](https://github.com/Asynchronous-0x4C/prismdesk-app/releases).

Windows will show a SmartScreen warning the first time — see
[docs/smartscreen.md](docs/smartscreen.md) for what it says and why.

## Requirements

| | |
|---|---|
| **PC** | Windows 11 64-bit, build 22000 or later, with administrator rights. Windows 10 is not supported and the installer stops on it. |
| **Encoder** | A GPU that can encode H.264 in hardware — NVIDIA NVENC, or an Intel or AMD encoder through Media Foundation. No AMD GPU has been tried here yet. |
| **Device** | Android 8.0 (API 26) or later with a hardware H.264 decoder. |
| **Network** | Both on the same LAN, wired or Wi-Fi. PrismDesk is not a way to reach your desktop from a café. |

Devices that have actually been tested are listed in
[docs/devices.md](docs/devices.md).

## How it works

```mermaid
flowchart LR
  subgraph PC["Windows 11 PC"]
    VD["PrismDesk virtual display<br/>(IddCx driver)"]
    CAP["Windows.Graphics.Capture<br/>scRGB FP16"]
    COL["GPU colour conversion<br/>PQ / P010"]
    ENC["Hardware encoder<br/>NVENC or Media Foundation"]
    INJ["Windows pen and touch injection"]
    VCAM["PrismDesk Camera<br/>(virtual camera)"]
    VD --> CAP --> COL --> ENC
  end
  subgraph TAB["Android device"]
    DEC["MediaCodec"]
    SCR["Screen"]
    PEN["Touch and pen"]
    CAM["Camera"]
    DEC --> SCR
  end
  ENC -- "video: UDP, AES-256-GCM" --> DEC
  PEN -- "input: TLS 1.3 or 1.2" --> INJ
  CAM -- "camera: UDP, AES-256-GCM" --> VCAM
```

1. **Install it on the PC.** One installer. It adds the display driver, the
   firewall rule and the start-up entry itself.
2. **Open the app on the device.** It finds the PC on your network by itself and
   asks once for the six-digit PIN the PC shows, or you scan the QR code the PC
   shows, which fills the PIN in.
3. **Leave it alone.** Restart the PC and it is listening again without being
   asked.

## A second Windows PC as the screen

An old laptop or a second PC can be the extra screen instead of an Android
device. **PrismDesk Client for Windows** shows the picture from your main PC,
plays its audio, and sends the second PC's mouse and keyboard back to it.

| | |
|---|---|
| **Second PC** | Windows 11 64-bit, build 22000 or later. No administrator rights. Windows 10 has not been tried, and the installer stops on it. |
| **Graphics** | A Direct3D 11 GPU that can decode H.264. H.265 is used only where the GPU supports it. Older PCs without hardware video decoding have not been tried. |
| **Network** | The same LAN as the host, wired or Wi-Fi. |
| **Licence** | The client has no licence key of its own. The Pro features it can use are the ones unlocked on the host. |

1. **Install it on the second PC.** It has its own installer, for your user
   account only, with no driver and no firewall rule. Windows may ask you to allow
   network access the first time you connect.
2. **Pick your PC from the list** and type the PIN the host shows. When the client
   shows the start of a certificate fingerprint, check that it matches the host's
   Connect page before you send the PIN.
3. **Click the picture** to send your mouse and keyboard to the host. Hold Esc for
   one second to take them back. Right-click the picture for the menu.

It reconnects to the last host by itself and can start in the notification area
when you sign in. The interface is in English or Japanese.

**Not in the Windows client:** pen and touch, the webcam, HDR, and scanning the QR
code.

## What else it does

| | |
|---|---|
| **Pen** | Pressure, tilt and rotation arrive as real Windows pen input, so pressure-sensitive apps see a pen and not a mouse. |
| **Webcam** | The device camera shows up on the PC as "PrismDesk Camera", a normal Windows camera. Tried in the Windows Camera app and Discord. |
| **Four at once** | Four devices on one PC, sharing a single capture and a single encoder. Four is the number that was verified, so four is the number published. |
| **Encrypted** | TLS 1.3 (1.2 on Android versions without it) on control and input; AES-256-GCM on video, audio and camera. The device pins the PC's certificate fingerprint. |
| **No account, no server** | No telemetry to us and **no automatic update check**. The PC reaches the internet only while you are pressing a button — **Check for updates** (one small file; no version, nothing about your PC) or **Activate** (our payment provider). One exception, on the device: the QR scanner is Google's ML Kit. The camera picture stays on the device, but ML Kit sends Google usage metrics; the [privacy policy](https://prismdesk.app/privacy) lists them. |

## Measured

| | |
|---|---|
| **4.9 Mbps** | Scrolling at 2944×1840, Balanced profile, H.265, SDR, encryption on. Version 1.2.0, on three nights between 20 October and 2 November 2026. |
| **8.0 Mbps** | Full-screen motion under the same conditions: the Balanced profile's ceiling. |
| **8.1 kbps** | Idle, on a still screen. Version 1.2.0; it moves a little from night to night. |
| **hdrSdrRatio 7.999703** | HDR end to end on a Pixel 9 — BT.2020 with a PQ curve, no silent fall back to SDR. An early build; HDR is part of Pro. |
| **12 of 12** | Sessions recovered after Wi-Fi was cut for 2, 5 and 10 seconds, four times each. Development builds, September 2026. |

**Test rig and method:** [https://prismdesk.app/#numbers](https://prismdesk.app/#numbers). Your numbers
will differ with your resolution, your content and your network.

## What it does not do — yet

- **No frame rate is advertised.** The rate follows what Windows composes for the
  virtual display and what your device manages to present, so it depends on your
  PC, your device and what is on screen.
- **Latency has no number here yet.** It can be estimated from the PC's `Present()`
  to the device's compositor, which leaves out both panels and has not been checked
  against a high-speed camera. On the current release that is one night of runs so
  far. If you know how you would measure it better, say so in
  [Discussions](https://github.com/Asynchronous-0x4C/prismdesk-app/discussions).
- **Long-run stability is not measured.** No multi-hour soak test has been run on
  a release build.
- **Windows 11 and Android only.** No macOS, no Linux, no iPad.
- **Closed source.** This repository holds the documentation, the issue tracker
  and the releases — not the product source.

Known problems live in [docs/known-issues.md](docs/known-issues.md).

## Documentation

Setup over Wi-Fi and USB, HDR, pen, webcam, devices, known issues and the FAQ
are listed in **[docs/](docs/README.md)** — also on the website at
[https://prismdesk.app/docs](https://prismdesk.app/docs). Japanese: [docs/ja/](docs/ja/README.md) ·
[https://prismdesk.app/ja/docs](https://prismdesk.app/ja/docs).

**Something not working?** Start with [Troubleshooting](docs/troubleshooting.md):
find the message you see, and what to do about it.

## Price

**US$22.** One-time purchase. No subscription, no account. The free edition covers the basics — one device, SDR, pen and touch input, and audio. Pro adds HDR, up to four devices at once, your device camera as a Windows webcam, and input device mode — the device as a pen tablet with shortcut keys for a screen your PC already has. Pro is sold by Polar
Software, Inc. as merchant of record, and one key covers three of your own
Windows PCs. If it does not work on a PC that meets the requirements and it
cannot be fixed with you, there is a refund within 14 days — see
[https://prismdesk.app/refund](https://prismdesk.app/refund).

## Getting help

| | |
|---|---|
| **Questions, ideas, "does it work on X?"** | [Discussions](https://github.com/Asynchronous-0x4C/prismdesk-app/discussions) |
| **Bugs and device reports** | [Issues](https://github.com/Asynchronous-0x4C/prismdesk-app/issues/new/choose) |
| **A security problem** | [SECURITY.md](SECURITY.md) — by email, not in a public issue |
| **Anything with an order number, a licence key or personal data in it** | [support@prismdesk.app](mailto:support@prismdesk.app) — do not put those in a public issue |
| **Privacy** | [privacy@prismdesk.app](mailto:privacy@prismdesk.app) · [https://prismdesk.app/privacy](https://prismdesk.app/privacy) |

What is worth reporting, which template to use, and why there are no pull
requests: [CONTRIBUTING.md](CONTRIBUTING.md).

## Legal

- [Terms of use](https://prismdesk.app/terms) · [Privacy policy](https://prismdesk.app/privacy) ·
  [Refunds](https://prismdesk.app/refund)
- Third-party licences:
  [Windows](THIRD_PARTY_NOTICES.txt) ·
  [Android app](THIRD_PARTY_NOTICES_ANDROID.txt)
- **This repository's text** — this README, everything under `docs/`, the issue
  templates and [CHANGELOG.md](CHANGELOG.md) — is licensed
  [CC BY 4.0](LICENSE): copy it, translate it, quote it, as long as you credit
  "PrismDesk documentation by async0x4c", link to https://prismdesk.app, and say if you
  changed anything. **The application itself is not published here** and is
  licensed separately ([terms of use](https://prismdesk.app/terms)); the PrismDesk name
  and logo are not covered. The two third-party notice files above keep each
  component's own licence.

PrismDesk is built by one person in Tokyo. Windows is a trademark of Microsoft
Corporation and Android is a trademark of Google LLC; PrismDesk is not
affiliated with either.
