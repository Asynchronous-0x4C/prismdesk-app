# FAQ

Questions people actually asked. New ones get added here rather than invented.

### Is it open source?

No. This repository holds the documentation, the issue tracker and the releases;
the product itself is closed source.

### Does it work over the internet, or from a café?

Not over the internet. The PC and the device have to be on the same local
network — over Wi-Fi, over Ethernet, or over [USB tethering](setup-usb.md).
PrismDesk is a second monitor, not remote desktop, and it is not a way to reach
your desktop from somewhere else.

With both in front of you in a café or a hotel, whose Wi-Fi often keeps devices
apart, turn on **Mobile hotspot** on the PC and connect the device to it — see
[Troubleshooting](troubleshooting.md#on-public-wi-fi).

### Does it work on Windows 10?

No. **Windows 11 64-bit, build 22000 or later.** The installer stops on anything
older rather than installing something that half works. Windows 10 has not been
tested, so it is not claimed.

### Does it work with an iPad, or on macOS or Linux?

No. Windows 11 on the PC side, Android 8.0 or later on the device side.

### What frame rate do I get?

We do not advertise one, and we would rather explain why than pick a number.

The rate follows what Windows composes for the virtual display and what your
device manages to present, so it depends on your PC, your device and what is on
screen. The free edition is the way to find out on your own hardware.

### How fast is it? What is the latency?

**There is no latency number here yet.** Our test tool can estimate one: from the
PC's `Present()` to the moment the device's compositor (SurfaceFlinger) presents
the frame. That interval leaves out both
panels, and it has not been checked against a high-speed camera, so its bias is
unknown. On the current release it is one night of runs so far.

If you know how you would measure it better, we would like to hear it —
[Discussions](https://github.com/Asynchronous-0x4C/prismdesk-app/discussions).

### Do I need a licence for every PC?

No. **One key covers three of your own Windows PCs.** PrismDesk is
US$22 — One-time purchase. No subscription, no account. The free edition covers the basics — one device, SDR, pen and touch input, and audio. Pro adds HDR, up to four devices at once, your device camera as a Windows webcam, and input device mode — the device as a pen tablet with shortcut keys for a screen your PC already has. Pro is sold by Polar Software,
Inc. as merchant of record. If it does not work on a PC that meets the
requirements and we cannot fix it with you, there is a refund within 14 days:
[https://prismdesk.app/refund](https://prismdesk.app/refund).

### Does it send anything to you?

**No usage data comes to us, ever.** No account, no telemetry, and **no automatic
update check**. The pixels go straight from your PC to your device.

**The host on your PC reaches the internet only while you are pressing one of two
kinds of button**, and never in the background or at start-up:

- **Check for updates** (Settings page) fetches one small file from our website
  that says which version is the latest. **No version number, nothing about your
  PC, and no identifier of any kind is sent** — we cannot tell one press from
  another. Nothing is downloaded or installed; if there is a newer version,
  PrismDesk says so and offers to open the download page.
- The three licence buttons below.

**Press neither, and the host never leaves your own network.**

**One exception, on the Android device: the QR scanner.** It is Google's ML Kit,
built into the app. The camera picture stays on the device, but ML Kit sends Google
usage metrics (device model, OS version, app version, an install identifier,
timings and the like) when the scanner runs. We cannot switch that off and we do
not receive them. The [privacy policy](https://prismdesk.app/privacy) lists them. Whether ML
Kit also sends anything if the scanner is never opened has not been measured.

**PrismDesk Pro contacts our payment provider, Polar, only when you press
Activate, Check license or Deactivate this PC** — never in the background and
never at start-up. What is sent is the licence key you typed in and a name for
this PC that the app shows you first. After that, Pro needs no connection,
and it keeps working even when Polar is unreachable. See
[https://prismdesk.app/privacy](https://prismdesk.app/privacy).

### Is my screen encrypted on the wire?

Yes. **TLS 1.3** on the control and input channels (TLS 1.2 on Android versions
without 1.3); **AES-256-GCM** on video, audio and camera. The device pins the PC's certificate fingerprint, which is why
connecting by QR code or connection URI is better than typing an address — those
two carry the fingerprint, and a typed address does not.

### Why does it want administrator rights?

Creating the virtual display requires them: the display node belongs to the
process that made it, and Windows only lets an elevated process make one. The
start-up entry the installer creates runs it elevated at sign-in, so you are not
asked every time.

### My drawing app ignores the pen

It is almost certainly set to WinTab. Switch it to **Windows Ink** — see
[Pen](pen.md).

### Do I have to turn HDR on?

No. Both ends check what they can do and pick HDR when it would actually look
different. The **Color space** setting says which answer your device will get
before you connect, and you can still choose SDR or HDR10 by hand.
See [HDR](hdr.md).

### I chose HDR10 and nothing changed

Most often the panel reports HDR support but cannot actually go brighter than
SDR; the app says so where you choose it. That is also why the automatic answer
on such a panel is SDR. See [HDR](hdr.md).

### Can I use more than one device at once?

Yes, with PrismDesk Pro: up to four, sharing one capture and one encoder. Four
is the number that was verified — see [Devices](devices.md). The free edition
connects one device at a time.

### Does sound come across?

Yes, the PC's audio can play on the device. It is chosen before connecting and
cannot be switched mid-session.

### What happens when I uninstall?

The driver, the firewall rules, the start-up entry and the virtual camera
registration all go, and settings and diagnostic logs are deleted by default —
the uninstaller offers to keep them if you would rather.

One thing stays: the driver's signing certificate that the installer added to
the machine's *Trusted Publishers*. To remove it, open `certlm.msc` →
**Trusted Publishers** → **Certificates** and delete the **Masato Okumura**
certificate.

See also: [Troubleshooting](troubleshooting.md) · [Known issues](known-issues.md) ·
[Devices](devices.md) ·
[Discussions](https://github.com/Asynchronous-0x4C/prismdesk-app/discussions)
