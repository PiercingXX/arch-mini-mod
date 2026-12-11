# NuVision 8" Tablet Drivers & Scripts

WiFi, Bluetooth, audio, backlight and auto-rotation fixes for the NuVision 8"
tablet (OEM board: TMAX TM800W610L, Atom x5-Z8300 Cherry Trail) on Arch Linux.

---

## 📦 What This Does

| Problem | Fix |
|---|---|
| WiFi needs board NVRAM | `brcmfmac43430a0-sdio.TMAX-TM800W610L.txt` (US country code + BT coexistence), also installed as the generic `brcmfmac43430a0-sdio.txt` |
| Random WiFi drops | `options brcmfmac roamoff=1`: the 2017 43430a0 firmware's roaming crashes `brcmf_bss_roaming_done` |
| WiFi latency spikes | NetworkManager `wifi.powersave = 2` |
| Bluetooth stutter | `btc_mode=1` coexistence params in the NVRAM |
| Suspend kills WiFi / crashes kernel | sleep targets masked, GDM/GNOME idle-suspend off, plus a `system-sleep` hook that reloads `brcmfmac` if it's ever re-enabled |
| No brightness control | `pwm-lpss pwm-lpss-platform` in the initramfs so the DSI backlight probes before i915 |
| Upside-down auto-rotate | hwdb mount matrix for the `KIOX000A` accelerometer, plus `iio-sensor-proxy` |
| Missing regulatory db | `wireless-regdb` |
| No audio | Intel SST firmware + `sof-firmware` |

---

## 🚀 Quick Install

Run the main installer script as root, then reboot:

```bash
sudo ./nuvision-tablet-drivers.sh
```

This installs the firmware, audio, and touchscreen/sensor support **and applies
every fix documented below** (WiFi stability, suspend disable, backlight,
auto-rotation). The individual `fix-*.sh` scripts remain for applying a single
fix to an already-installed system.

---

## 📶 WiFi Dropouts / Bluetooth Stutter Fix

If WiFi randomly disconnects or Bluetooth is unusable while WiFi is on
(applies to the BCM43430a0 / AP6212 chip, also found in the TMAX TM800W610L):

```bash
sudo ./fix-wifi-bt.sh
```

Then reboot. This does three things:

- **`roamoff=1`** (`/etc/modprobe.d/brcmfmac.conf`) — the 2017 43430a0 firmware's
  internal roaming engine crashes `brcmfmac` (look for `brcmf_bss_roaming_done`
  WARNs in `dmesg`) and drops the connection; this hands roaming to wpa_supplicant.
- **WiFi powersave off** (`/etc/NetworkManager/conf.d/wifi-powersave-off.conf`) —
  SDIO powersave on this chip causes latency spikes and drops.
- **BT/WiFi coexistence NVRAM** — the stock NVRAM had no `btc_mode`/`btc_params`,
  so Bluetooth lost every fight for the shared 2.4GHz antenna. The updated
  `brcmfmac43430a0-sdio.txt` enables coex arbitration and sets `ccode=US`.

---

## 🔄 Screen Auto-Rotation

The accelerometer (Kionix KIOX000A) mount matrix is installed by the main script
via `/etc/udev/hwdb.d/61-sensor-local.hwdb`, and the FTSC1000 touchscreen works
out of the box with `hid-multitouch` — on GNOME Wayland, touch input follows the
screen rotation automatically. If the screen does not auto-rotate, GNOME's
orientation lock is probably on. Turn it off (as your user, not root):

```bash
gsettings set org.gnome.settings-daemon.peripherals.touchscreen orientation-lock false
```

The panel is portrait-native (1200x1920) and the tablet is portrait-natural,
so the boot console and login screen already render correctly — no
`panel_orientation` kernel quirk is needed. Only if you want the boot screen
in landscape instead, add `video=DSI-1:panel_orientation=right_side_up` (or
`left_side_up`) to the `options` line in `/boot/loader/entries/*.conf`.

---

## 😴 WiFi Dead After Suspend Fix

The BCM43430a0 fails to re-probe when waking from s2idle — `dmesg` shows
`brcmf_ops_sdio_resume: Failed to probe device on resume` (err -110) and WiFi
stays dead until reboot. This looks like "WiFi randomly drops" because it
happens every time the tablet sleeps (e.g. a power-button press). Fix:

```bash
sudo ./fix-suspend-wifi.sh
```

This installs a systemd sleep hook that unloads `brcmfmac` before suspend and
reloads it on wake, plus `wireless-regdb` and `iw`. No reboot needed.

Note: suspend on this Cherry Trail platform is generally fragile (one suspend
attempt crashed the kernel outright). The recommended setup is to disable
suspend entirely:

```bash
# in-session triggers (run as your user, not root):
gsettings set org.gnome.settings-daemon.plugins.power power-button-action nothing
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type nothing
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type nothing
# GDM login-screen idle suspend + mask systemd sleep targets:
sudo ./fix-disable-suspend.sh
```

---

## 🔆 Brightness / Night Light Fix

If brightness control is flaky and GNOME night light misbehaves, check `dmesg`
for `i915 ... Failed to get the SoC PWM chip`. i915 loads from the initramfs
but the Cherry Trail SoC PWM driver doesn't, so the DSI backlight probe fails
and the system falls back to broken `acpi_video*` firmware backlights. Fix:

```bash
sudo ./fix-backlight.sh   # adds pwm-lpss + pwm-lpss-platform to initramfs
```

Reboot and confirm `/sys/class/backlight/intel_backlight` exists.

---

## 📝 Notes & Troubleshooting

- `nuvision-tablet-drivers.sh` must be run with `sudo` (it does **not** escalate privileges itself).
- WiFi uses the in-kernel `brcmfmac` driver (SDIO). Don't install `broadcom-wl`;
  it's for PCIe Broadcom cards.
- Bluetooth is on the on-board UART (`hci_uart`), not USB, so reloading `btusb` does nothing.
- The kernel loads `brcm/brcmfmac43430a0-sdio.TMAX-TM800W610L.txt` first (matched
  from DMI), then falls back to `brcmfmac43430a0-sdio.txt`. Both hold the same NVRAM.
- Check what firmware loaded: `journalctl -k -b | grep brcmfmac`
- Check backlight: `/sys/class/backlight/intel_backlight` should exist.

---

## 📄 License

MIT © PiercingXX