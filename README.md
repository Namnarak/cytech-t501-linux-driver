<!-- CYTECH_README_REFRESH:START -->
<div align="center">

<a href="https://github.com/Namnarak/cytech-t501-linux-driver"><img width="100%" alt="Cytech T501 Driver banner" src="https://capsule-render.vercel.app/api?type=waving&color=0:181A22,100:E879F9&height=210&section=header&text=Cytech%20T501%20Driver&fontSize=43&fontColor=ffffff&fontAlignY=36&desc=Native%20Linux%20tablet%20input%20for%20the%20T501&descAlignY=59&descSize=16"></a>

<img alt="PROJECT: Linux Driver" src="https://img.shields.io/badge/PROJECT-Linux%20Driver-E879F9?style=flat-square&labelColor=181A22"> <img alt="STACK: HID · DKMS" src="https://img.shields.io/badge/STACK-HID%20%C2%B7%20DKMS-E879F9?style=flat-square&labelColor=181A22">

<p><strong>Native Linux tablet input for the T501</strong></p>

<a href="https://github.com/Namnarak/cytech-t501-linux-driver/releases">Releases</a> · <a href="https://github.com/Namnarak/cytech-t501-linux-driver/issues">Issues</a> · <a href="https://github.com/Namnarak/cytech-t501-linux-driver">Source</a>

</div>
<!-- CYTECH_README_REFRESH:END -->

---

> [!WARNING]
> **v1.0.12 current test release.** It fixes an endpoint-stall resubmit loop and shared Ctrl release across pad buttons, and adds suspend/resume support. The driver reads interface 1's 64-byte interrupt endpoint (`0x83`) directly, sends the vendor full-area sequence through USB control transfers, and now exposes all twelve frame buttons as remappable Linux input buttons. It is working on the tested T501, but broader hardware testing is still welcome.

Native Linux HID driver research for the SZ PING-IT / Gotop **T501** graphics tablet with USB ID `08f2:6811` and product string **`[T501] Driver Inside Tablet`**.

This driver was reverse-engineered from the tablet's bundled Windows driver and the vendor's 2018 macOS `MyTabletDaemon`. The goal is to expose the device as a real Linux tablet instead of translating it into a relative mouse.

## Current status

- Protocol decoding: working
- PC/full-area initialization: working
- Absolute coordinates / pressure model: working
- Kernel HID device creation: working
- Kernel USB/HID report transport: direct interrupt URB on endpoint `0x83`, working on the tested device
- Direct feature-report control path: working on the tested device
- Native frame buttons: 12 distinct remappable buttons
- Userspace absolute-tablet path: retained only as a development fallback

## Intended features

- Native absolute pen coordinates
- Pressure reporting (`0..2047`)
- Pen tip / proximity
- Two stylus side buttons
- 12 individually addressable tablet frame buttons
- PC/full-area mode initialization
- Keeps the built-in driver CD / mass-storage interface untouched
- DKMS support for automatic rebuilds after kernel updates

## Tested hardware

```text
USB: 08f2:6811
Manufacturer: SZ PING-IT INC.
Product: [T501] Driver Inside Tablet
```

`08f2:6811` is reused by other tablet-family devices, so the driver also checks the product name and is intended for this T501 variant.

## Build

Requirements on Arch/CachyOS:

```bash
sudo pacman -S --needed base-devel linux-headers dkms clang llvm
```

The driver needs Linux 4.18 or newer (it uses the four-argument `hid_register_report()`).

Build against the running kernel:

```bash
make LLVM=1
```

Load manually for testing:

```bash
sudo insmod hid-cytech-t501.ko
```

v1.0.12 bypasses the broken generic-HID receive path for the vendor packet stream. It still uses the Linux HID layer for device binding (hidraw is exposed on the control interface only), but owns a direct interrupt URB for endpoint `0x83`.

## Quick install from the latest GitHub release

```bash
curl -fsSL https://raw.githubusercontent.com/Namnarak/cytech-t501-linux-driver/main/bootstrap-install.sh | bash
```

The bootstrap installer downloads the signed release source archive from GitHub, then installs the module through DKMS.

## DKMS install

The installer also installs the udev tablet-pad classification rule for the frame buttons.

```bash
sudo mkdir -p /usr/src/cytech-t501-1.0.12
sudo cp hid-cytech-t501.c Makefile dkms.conf /usr/src/cytech-t501-1.0.12/
sudo cp 99-cytech-t501-pad.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo dkms add -m cytech-t501 -v 1.0.12
sudo dkms build -m cytech-t501 -v 1.0.12
sudo dkms install -m cytech-t501 -v 1.0.12
sudo modprobe hid-cytech-t501
```

When the kernel path works, Linux exposes input devices similar to:

```text
Cytech T501 Pen
Cytech T501 Pad Buttons
```


## Tablet frame buttons

The T501 sends twelve distinct frame-button values. Older revisions of this driver hard-coded them to keyboard shortcuts. v1.0.11 exposes them as real evdev pad buttons instead:

```text
Pad1..Pad10  -> BTN_0..BTN_9
Pad11        -> BTN_TRIGGER_HAPPY1
Pad12        -> BTN_TRIGGER_HAPPY2
```

The included udev rule marks `Cytech T501 Pad Buttons` as `ID_INPUT_TABLET_PAD=1`, so libinput/Wayland compositors can treat it as a tablet pad rather than a keyboard or joystick. Stylus side buttons remain `BTN_STYLUS` and `BTN_STYLUS2`.

On labwc, the compositor currently exposes pad mappings as `Pad`, `Pad2`, ... `Pad9`; additional buttons are still available at the evdev level for applications/remappers.

### Compatibility shortcuts

By default (`legacy_pad_shortcuts=1`), the driver creates a separate `Cytech T501 Pad Shortcuts` keyboard device and emits the vendor-style shortcut there. Keeping keyboard events on a separate input device avoids compositors classifying them as tablet-pad-only and ignoring the shortcut keys. Set `legacy_pad_shortcuts=0` to expose only native pad buttons.

## Wayland / compositor mapping

The driver intentionally does not know about monitors. Output mapping belongs to the compositor.

For **labwc**, for example:

```xml
<tablet rotate="0" mouseEmulation="no">
  <mapToOutput>HDMI-A-1</mapToOutput>
  <area top="6.75" left="0.0" width="256.0" height="144.0" />
  <map button="Stylus" to="Right" />
  <map button="Stylus2" to="Middle" />
</tablet>
<tabletTool motion="absolute" minPressure="0.0" maxPressure="1.0" />
```

Adjust the output name and active area for your display/tablet setup.

## Debugging

Enable sampled packet logging:

```bash
sudo modprobe hid-cytech-t501 debug_packets=1
sudo journalctl -kf
```

Pressure thresholds can be changed with module parameters:

```text
pressure_hover
pressure_full
pressure_press
pressure_release
```

## Reverse engineering notes

See [`REVERSE_ENGINEERING.md`](REVERSE_ENGINEERING.md) for packet format, feature reports, and evidence recovered from the vendor macOS driver.

## License

GPL-2.0-only. See [`LICENSE`](LICENSE).

### Pad bitfield note (v1.0.11)

The frame-button bytes are an **active-low bitfield**, not one 16-bit key value. This means simultaneous presses are valid. v1.0.11 decodes each of the 12 bits independently and emits correct press/release transitions; e.g. `0xfa33` represents two active buttons rather than an unknown key.


### Default frame-button actions

v1.0.11 keeps native pad button events and, by default, also emits the vendor-style keyboard shortcuts so the buttons work immediately in ordinary desktop applications. Disable this compatibility layer with `legacy_pad_shortcuts=0` if you only want raw remappable pad buttons.

---

<!-- CYTECH_STAR_HISTORY:START -->

## Star History

<a href="https://github.com/Namnarak/cytech-t501-linux-driver/stargazers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Namnarak/cytech-t501-linux-driver/refs/heads/main/assets/star-history-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Namnarak/cytech-t501-linux-driver/refs/heads/main/assets/star-history-light.svg" />
    <img alt="Star history for Namnarak/cytech-t501-linux-driver" src="https://raw.githubusercontent.com/Namnarak/cytech-t501-linux-driver/refs/heads/main/assets/star-history-light.svg" width="1100" />
  </picture>
</a>

<sub>Updated automatically from GitHub's dated stargazers. Only currently starred accounts are included.</sub>

<!-- CYTECH_STAR_HISTORY:END -->
