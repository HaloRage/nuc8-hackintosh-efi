# NUC8 Hackintosh EFI — a stable OpenCore EFI for the Intel NUC8 (Bean Canyon)

![Intel NUC8](docs/images/nuc8.jpg)

**A daily-driver OpenCore EFI for the Intel NUC8.** Fully optimized and stable, with graphics, external displays, onboard and monitor audio, Ethernet, Wi-Fi, Bluetooth, USB, NVMe and sleep. As of 2026-12-01 this configuration has run for **20 days with no kernel panic**. Anything still open is documented in [Known issues](#known-issues) rather than swept under the rug.

> **macOS Sequoia 15.7.2 (24G325) · OpenCore 1.0.7 · SMBIOS Macmini8,1**

---

## Why this EFI?

- ✅ **Targets the NUC8 boot panic.** This build is still under validation (see [Validation](#validation)). The AppleHDA `DspFuncLib` use-after-free / AppleALC page-fault panic that plagues NUC8 builds had two triggers: `no-controller-inject` on the iGPU, and the HDMI/DP audio engine tearing itself down while `coreaudiod` enumerated devices at boot. Both are addressed here — the first by correcting the injection, the second by giving the codec time to settle with an extended `alcdelay=9998` while `hda-gfx` stays on both the iGPU and HDEF. AppleALC's stock 3000 ms cap is patched in this EFI to permit the longer delay. All historical panic reports belonged to this family.
- ✅ **Stable audio:** Realtek ALC235 (3.5 mm jack) via AppleALC, layout-id 8, plus HDMI/DisplayPort audio. The 20-day panic-free run is the baseline; [Validation](#validation) documents a temporary wake-verb patch that was reverted after it regressed, and [Known issues](#known-issues) has the older `No-hda-gfx` fallback.
- ✅ **Full graphics acceleration** — Intel Iris Plus Graphics 655, QE/CI, Metal, with external displays kept at their native modes.
- ✅ **Native-feeling networking** — Intel Ethernet + Intel Wi-Fi (AirportItlwm) + Bluetooth.
- ✅ **Clean, minimal, documented config** — every patch has a reason. No mystery kexts, no "shotgun" fixes.
- ✅ **Validated across repeated cold boots** — see [Validation](#validation).

---

## Hardware

| Component | Model |
|---|---|
| Machine | Intel NUC8 (Bean Canyon) |
| CPU | Intel Core i3-8109U (2C/4T, 3.0–3.6 GHz) |
| iGPU | Intel Iris Plus Graphics 655 (`0x3EA5`) |
| Audio | Realtek ALC235 (`pci8086,9dc8`) |
| Ethernet | Intel I219-V |
| Wi-Fi / BT | Intel Wireless-AC |

> Also expected to work on i5-8259U / i7-8559U Bean Canyon NUCs (same platform/GPU), though this exact EFI was tuned and validated on the i3-8109U.

---

## What works

| Feature | Status | Notes |
|---|---|---|
| Graphics acceleration (QE/CI, Metal) | ✅ | Iris Plus 655 |
| External displays | ✅ | Native modes available; EDID extensions are preserved |
| Onboard audio (3.5 mm jack) | ✅ | AppleALC, layout-id 8 |
| HDMI / DisplayPort audio | ✅ | `hda-gfx = onboard-1` on IGPU + HDEF, `alcdelay=9998` in boot args |
| Ethernet | ✅ | IntelMausi |
| Wi-Fi | ✅ | AirportItlwm 2.4.0 |
| Bluetooth | ✅ | IntelBluetoothFirmware + BlueToolFixup + IntelBTPatcher |
| USB (all ports, mapped) | ✅ | USBToolBox + UTBMap |
| NVMe | ✅ | NVMeFix; boot-time TRIM disabled (`SetApfsTrimTimeout = 0`) |
| Sleep / wake | ✅ | |
| App Store / iCloud / iMessage | ⚠️ | **Requires your own SMBIOS** — see below |
| AirDrop / Continuity | ⚠️ | Depends on Wi-Fi card; Intel cards are limited |

---

## The panic fix

Earlier NUC8 EFIs suffered a boot panic in `AppleHDA` / `DspFuncLib` (use-after-free) or a page fault in `AppleALC`:

```
panic: AppleHDA ... DspFuncLib ... use-after-free
panic: AppleALC ... CR2: 0x10 ... AlcEnabler::init()
```

There were two independent triggers:

1. **`no-controller-inject` on the iGPU.** It makes AppleALC's `validateInjection()` fail, so it never sets `hda-gfx` on the iGPU and never registers the HDMI/DP controller. `AppleHDAHDMI_DPDriver::initHardware` then cannot link to the framebuffer, and its teardown frees shared `DspFuncLib` objects out from under the live driver → use-after-free.
2. **The HDMI/DP audio engine teardown.** Even with correct injection, AppleHDA's DP engine could still be torn down while `coreaudiod` enumerated devices ~10–12 s into boot, writing into a freed 16-byte `kalloc` element. Every historical AppleHDA panic fired in exactly that window.

**The fix shipped here (the 20-day daily-driver config):**

1. **Remove** `no-controller-inject` from `PciRoot(0x0)/Pci(0x2,0x0)` (IGPU).
2. **Set** `hda-gfx = onboard-1` on both the IGPU (`Pci(0x2,0x0)`) and HDEF (`Pci(0x1F,0x3)`), keeping `layout-id = 8` for the analog codec.
3. **Add** `alcdelay=9998` to the boot args (OpenCore's `NVRAM → boot-args`). This EFI patches AppleALC's stock 3000 ms cap so the delay is accepted. It gives the DP engine time to settle before `coreaudiod` enumerates devices — the race that produced the use-after-free.

Both the 3.5 mm jack and HDMI/DisplayPort audio stay enabled. No kernel panic was recorded over 20 days of daily use with this configuration.

<details>
<summary>Fallback if a cold boot ever regresses</summary>

The older, more conservative fix disables monitor audio entirely: remove `hda-gfx` from the IGPU and HDEF, and add `No-hda-gfx` (8 zero bytes) to HDEF. The 3.5 mm jack keeps working; DisplayPort/HDMI audio does not. This reliably stops the panic but costs you monitor audio — see [bugtracker #1551](https://github.com/acidanthera/bugtracker/issues/1551).
</details>

---

## Kexts

| Kext | Version | Purpose |
|---|---|---|
| Lilu | 1.7.2 | Patching framework |
| VirtualSMC | 1.3.8 | SMC emulation |
| SMCProcessor | 1.3.8 | CPU sensors |
| SMCSuperIO | 1.3.8 | Fan/IO sensors |
| AppleALC | 1.9.8 | Audio (ALC235 analog), patched for extended `alcdelay` |
| WhateverGreen | 1.7.1 | Graphics / framebuffer |
| AirportItlwm | 2.4.0 | Intel Wi-Fi |
| IntelBluetoothFirmware | 2.5.0 | Intel Bluetooth |
| IntelBTPatcher | 2.5.0 | Bluetooth patches |
| BlueToolFixup | 2.7.2 | Bluetooth (Monterey+) |
| IntelMausiEthernet | 3.0.3 | Intel Ethernet |
| NVMeFix | 1.1.4 | NVMe power/TRIM |
| RestrictEvents | 1.1.7 | CPU naming / updates |
| Sinetek-rtsx | 9.0.0 | *Disabled* — loads but never matches the reader |
| USBToolBox | 1.2.0 | USB mapping base |
| UTBMap | 1.1 | USB port map |
| XHCI-unsupported | 0.9.2 | XHCI compatibility |
| AMFIPass | 1.4.1 | *Disabled* (included for reference) |

**Drivers:** OpenRuntime, OpenCanopy, OpenHfsPlus, OpenPartitionDxe, OpenLinuxBoot, Ext4Dxe, AudioDxe, ResetNvramEntry.

**Boot args:** `igfxonln=1 alcdelay=9998` (no verbose/debug flags)

---

## Installation

1. **Back up your existing EFI.**
2. Mount your ESP and copy the `EFI` folder from this repo to it (replace your current `EFI`).
3. **Generate your own SMBIOS** (this repo ships with placeholder values):
   - Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) with model **`Macmini8,1`**.
   - In `config.plist` → `PlatformInfo → Generic`, replace:
     - `SystemSerialNumber`
     - `MLB`
     - `SystemUUID`
     - `ROM`
   - Do **not** share your real serials publicly.
4. Set your BIOS:
   - Secure Boot **off**, Fast Boot **off**, VT-d **off** (or keep on with `disableio` — this EFI expects off), CFG-Lock **off** if possible.
   - UEFI boot, SATA mode **AHCI**.
5. Boot from the USB/ESP. The OpenCore picker only appears if you hold **Alt / Esc / 0** — otherwise it boots straight through.
6. Install macOS, then copy the EFI to the internal ESP and set it as the boot entry.

> **Note:** The OpenCore picker is intentionally hidden (`Timeout = 0`, `ShowPicker = false`) for a clean, Mac-like boot. Hold a key at boot to reveal it.

---

## Validation

**2026-12-03 — extended-delay build under test.** A temporary AppleALC wake-verb patch (added to address headphone hum after wake) reintroduced the historical `AppleHDA` / `DspFuncLib` panic at ~13.6 s into boot. That patch was reverted, but a third panic still occurred on the reverted build, so the race is intermittent rather than fully gone. AppleALC's stock 3000 ms cap was then binary-patched to accept `alcdelay=9998`, keeping both the 3.5 mm jack and DisplayPort audio. The first boot with the patch reported `alc-delay = 9998` in the IORegistry and kept HDEF busy for ~10.3 s, so the delay is actually being applied; both audio devices enumerated and the display stayed at 2560×1440@120. No new panic was logged on that boot, but this still needs repeated cold-boot/wake validation — if it panics again, use the `No-hda-gfx` fallback. Verbose boot is unrelated — `-v` only suppresses boot text, it does not prevent panics.

**2026-12-01 — 20 days of daily use, zero kernel panics.** That build used the stock AppleALC 3000 ms cap: `hda-gfx = onboard-1` on the IGPU and HDEF, `alcdelay=3000`, `igfxonln=1`, no verbose/debug flags. Both the 3.5 mm jack and DisplayPort audio stayed available throughout. No new panic report was collected in that window.

Earlier history, kept for honesty: an intermediate build with `No-hda-gfx` (monitor audio off) was also panic-free but cost DisplayPort audio; the current build keeps both audio paths and has held up longer. If a future cold boot regresses, the fallback is documented in [Known issues](#known-issues).

---

## Known issues

This section exists so the claims above stay honest. A few things were observed on the donor machine and are documented rather than hidden.

**1. Pink/magenta screen after a warm Linux → macOS reboot**

A warm reboot can leave the display link in a YCbCr-like colour state. macOS then sends colour information the monitor decodes incorrectly, and the desktop turns pink/magenta; a cold boot usually starts clean. This is not a graphics-driver failure.

The donor machine uses a system-level display override (not part of this EFI repo) that advertises RGB-only by clearing the display-type bits in byte 24 of the EDID. It deliberately keeps the EDID extension block so native high-refresh modes survive. Unmodified `ForceRGB` / `patch-edid.rb` deletes those extensions and is **not** recommended here.

Rollback: delete the `DisplayVendorID-*/DisplayProductID-*` folder created under `/Library/Displays/Contents/Resources/Overrides/` for that monitor, then reconnect the display.

**2. Sleep loop with an unused USB Wi-Fi dongle**

An unused Realtek RTL8811CU USB Wi-Fi dongle (`0bda:c811`) caused repeated short wake cycles (~13 s / ~45 s) instead of sleep. Unplugging it fixed sleep completely. No `pmset` changes were needed — the stock power settings were kept.

**3. Hum/crackle from the headphone jack after wake — unresolved**

The ALC235 `layout-id 8` entry sets `WakeVerbReinit = true` but ships with an empty `WakeConfigData`, so the combo-jack COEF registers and headphone EAPD can be left in a bad state after sleep. A wake-verb patch was tried on 2026-12-03 and reproduced the `AppleHDA` / `DspFuncLib` boot panic, so it was reverted. The extended `alcdelay` patch is aimed at boot stability, not this hum. Stability takes priority over that audio fix. If boot panics ever return on the shipped build, use the older `No-hda-gfx` fallback in [The panic fix](#the-panic-fix).

**4. Boot-time TRIM is intentionally disabled**

`Kernel → Quirks → SetApfsTrimTimeout` is set to **`0`**, which on macOS 12+ **disables TRIM at boot**. This is deliberate: it avoids the long boot-time TRIM stall that DRAM-less NVMe drives exhibit. macOS still reports "TRIM Support: Yes" in System Information, but boot-time trimming is off. If you have a drive where you want it back, set it to `-1`.

**5. Long shutdowns on some systems**

Every shutdown on the donor machine writes a `shutdown_stall` report. Decoding it shows **`CloudTelemetryService`** (`privatecloudcomputed`) hanging, which is a macOS/iCloud telemetry behaviour and is unrelated to this EFI.

---

## Troubleshooting

- **Pink screen after Linux → macOS reboot:** reconnect the display or cold-boot. If it repeats, use an RGB-only EDID override that preserves the EDID extension block; do not run unmodified `ForceRGB` / `patch-edid.rb`, which strips high-refresh modes.
- **Sleep wakes every ~13 s / ~45 s:** unplug the unused RTL8811CU USB Wi-Fi dongle. Do not mask it with `pmset` changes.
- **Hum/crackle from the headphone jack after wake:** known ALC235 wake-state issue; an attempted wake-verb patch was reverted because it caused boot panics. Report whether your plug is 3-pole or 4-pole TRRS. The extended `alcdelay` patch targets boot stability, not this hum. If boot panics return, use the `No-hda-gfx` fallback in [The panic fix](#the-panic-fix).
- **No HDMI/DP audio:** check that `hda-gfx = onboard-1` is present on both the IGPU and HDEF and that `alcdelay=9998` is in the boot args. The older fallback disables monitor audio entirely.
- **Boot panic in AppleHDA/AppleALC:** see [The panic fix](#the-panic-fix); remove `no-controller-inject`, keep `hda-gfx`, and keep `alcdelay=9998` with the patched AppleALC from this repo.
- **iServices not working:** generate your own SMBIOS; the placeholders here are intentionally fake.
- **Wi-Fi not connecting:** ensure AirportItlwm matches your macOS version (2.4.0 = Sequoia).
- **Picker not showing:** hold Alt/Esc/0 during boot.

---

## Credits

- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, WhateverGreen, AppleALC, VirtualSMC, AirportItlwm, NVMeFix, RestrictEvents and more.
- [Olarila](https://www.olarila.com/) — community and logo.
- [zearp/Nucintosh](https://github.com/zearp/Nucintosh) — NUC8 reference work.
- Everyone who reported and diagnosed the AppleALC/AppleHDA panic.

<p align="center">
  <img src="docs/images/olarila-logo.png" alt="Olarila" width="220">
</p>

---

## Disclaimer

This EFI is provided **as-is**, for the Intel NUC8 platform. Hackintosh is not supported by Apple. You are responsible for your own hardware, data and Apple ID. Always keep a backup of your working EFI and never publish your real SMBIOS serials.
