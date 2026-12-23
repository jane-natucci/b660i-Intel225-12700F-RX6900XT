# RX 6900 XT: crash and fan findings

Written 2026-12-23 from Windows 11 on the same PC, to continue from macOS.
**Nothing in the EFI has been changed yet.** This is only a report and a plan.

Labels used below:

- **Measured** - read from the card or from Windows logs on this PC.
- **Reported** - seen by the owner, not captured in a log.
- **Read online** - from forums or guides, not tested here.

## The problem

- **Reported:** in macOS the card gets warm, the fans don't seem to blow enough, and the machine shuts off.
- The custom fan curve made in Windows doesn't apply in macOS. AMD Software applies it while Windows is running; it isn't stored on the card.

## Read this first: the missing curve may not be the whole cause

1. **The card cools itself without the custom curve.** Measured in Windows while AMD Software was broken and the curve was apparently not applied: fans off at 56-59 °C, then on by themselves at 61 °C (1050 RPM, 31 %). This looks like the card's normal Zero RPM behaviour. Fans standing still below about 60 °C is not a fault.
2. **The same PC also crashed hard in Windows.** The Windows log has 18 unexpected shutdowns in December 2026, the last on 12-16 at 01:51. None were logged between the graphics driver update on the evening of 12-16 and 12-23.
3. **No overheating was ever recorded.** The highest hotspot measured was 67 °C, in a fairly light game load (up to about 115 W). The temperature at the moment of a crash is unknown, in Windows and in macOS.

So heat is a suspect, not a proven cause. Power delivery (PSU, PCIe power cables), the card itself, or a macOS kernel panic are also possible. **Measure before changing the EFI.**

## Hardware facts (measured)

| Item | Value |
|---|---|
| Card | RX 6900 XT, AMD reference design, Navi 21 |
| PCI IDs | vendor `1002`, device `73BF`, revision `C0`, subsystem `0E3A1002` |
| Video BIOS | `113-D4120100-100` |
| PCIe link | 4.0 x16 |
| Device path in `config.plist` | `PciRoot(0x0)/Pci(0x1,0x0)/Pci(0x0,0x0)/Pci(0x0,0x0)/Pci(0x0,0x0)` (matches the location Windows reports) |
| ACPI path in Windows | `\_SB.PC00.PEG1.PEGP` |
| Monitor | 3840x2160, 60 Hz |
| Spare card | RX 6600, also worked in this Hackintosh |

## What happened in Windows

- **12-14:** one blue screen, code `0x1E`. The dump was not analysed.
- **12-15:** one corrected PCIe hardware error (WHEA 17), and 4 seconds later a game lost the graphics device. Black screens, sometimes with the fans at full speed, needing the power cord pulled.
- **12-15:** the card was found disabled in Device Manager (Code 22). Re-enabling gave Code 31 until a full power-off.
- **With the RX 6600 fitted instead:** no crashes logged, but that was a short test.
- **12-16 evening:** driver updated to 26.11.2, then AMD updated itself to 26.12.1 on 12-17 and reset the fan curve.
- **After the update:** no unexpected shutdowns logged up to 12-23. This is encouraging, not proof of a fix.
- Several crashes of one Vulkan game (12-16 and 12-20) closed only the game, not the PC. Two of the errors were "out of device memory" and "device lost", so a graphics problem is not ruled out.

## The Windows fan curve

Saved in [`windows-fan-curve.xml`](windows-fan-curve.xml). It can only be imported in AMD Software on Windows.

| Temperature | Fan speed |
|---|---|
| 32 °C | 25 % |
| 50 °C | 27 % |
| 66 °C | 62 % |
| 85 °C | 77 % |
| 100 °C | 100 % |

Measured with it active: fans still started only at about 62 °C, rose to 49 %, and brought the card from 62 °C to 57 °C in about 12 seconds.

## Current macOS setup (from this repo)

- SMBIOS `MacPro7,1`. The README lists Tahoe 26.4.1 as the latest version tested.
- Boot args: `alcid=99 e1000=0 keepsyms=1 debug=0x100 -ctrsmt -ibtcompatbeta agdpmod=pikera -lilubetaall`
- Lilu 1.7.2, WhateverGreen 1.7.0, VirtualSMC 1.3.2.
- RadeonSensor and SMCRadeonGPU 0.3.3 are enabled. They only **read** the temperature; they don't control the fans.
- The GPU's DeviceProperties hold one entry, `CFG,CFG_USE_AGDC`. There is **no fan or PowerPlay setting**, so macOS uses the card's defaults.

The live EFI may differ from this repo. Compare them first.

## Plan for macOS

### Step 1: find out why it shuts off (changes nothing)

```bash
# macOS version
sw_vers

# Why the last shutdowns happened
log show --last 7d --predicate 'eventMessage CONTAINS "Previous shutdown cause"' --style compact

# Kernel panic reports
ls -lt /Library/Logs/DiagnosticReports | head -30

# Is the card recognised?
system_profiler SPDisplaysDataType
```

- **A panic report exists:** it's a software or driver crash. Read the report before touching the fans.
- **No panic, instant power-off:** points to power or a protection shutdown.
- Also write down: does it black-screen, restart, or switch off completely? Are the fans still, normal, or at full speed? How long after boot?

### Step 2: watch the temperature

Use a monitor that reads VirtualSMC sensors (for example iStat Menus) and keep the GPU temperature visible until the crash.

- **Above 65-70 °C with the fans still stopped:** the fans really are the problem. Shut down and go to step 3.
- **Fans start at about 60 °C and it still dies at 60-75 °C:** heat is unlikely. Look at power and the card.
- **Stop the test at 90 °C.** Don't wait for the card to protect itself.

If no temperature shows up, sensor support may be the problem: RadeonSensor is archived, and ChefKissInc/SMCRadeonSensors is its successor. Its notes say to remove the old RadeonSensor/SMCRadeonGPU pair first.

### Step 3: make the fans start earlier

macOS has no fan slider for this card. The known method is a **SoftPowerPlayTable**: a modified copy of the card's own power table that OpenCore passes to macOS. The video BIOS is not flashed, and removing the entry undoes it.

**Read online, and it conflicts:**

- One guide says that since macOS Ventura 13.4, switching Zero RPM *off* this way has no effect. Its workaround is to leave Zero RPM **on** and lower the temperatures: start 60 -> 40 °C, stop 50 -> 35 °C.
- An RX 6600 XT owner on Sonoma 14.3 reported that the table did nothing.
- **No confirmed result was found for an RX 6900 XT, or for Sequoia or Tahoe.** Treat this as an experiment.

How:

1. **Back up the live EFI** to a USB stick that boots, and test that it boots.
2. **Already done (12-23):** the video BIOS and the stock power table are saved on the Windows drive (NTFS, not encrypted, readable from macOS), in the user's `Documents/RX6900XT-for-Hackintosh/`. They are not in this repo on purpose: it is public.
   - `RX6900XT-vbios.rom`: 44032 bytes, version `113-D4120100-100`, checksum valid. SHA-256 `8d0dabdac2e7cadee69eebd165dd2608e4df7b2ffb9e8b10f7d517e3c0899ffd`
   - `RX6900XT-stock-power-table.bin`: 2470 bytes, table revision 15.0, unmodified. SHA-256 `7b0ff7b3085f477a9142a476124b5cdb3e202dc32a61a9c9e443aa7020d45a4e`
   - The ROM is the copy the firmware gives Windows (ACPI `VFCT` table), not a full flash dump. Use it to make the fan table; **never flash it to the card**.
3. Make the edited table: Zero RPM stays enabled, start 40 °C, stop 35 °C. Either use MorePowerTool in Windows and save as `.reg`, or try the `upp` tool (https://github.com/sibradzic/upp) on the stock table in macOS (not tested here). Compare with the stock table: only the fan temperatures should differ.
4. Convert the `PP_PhmSoftPowerPlayTable` value to one plain hex string.
5. In macOS, confirm the GPU path with `gfxutil -f GFX0`.
6. In `config.plist`, under that path in `DeviceProperties > Add`, add `PP_PhmSoftPowerPlayTable`, type `Data`, with that value.
7. If the live EFI is vaulted, re-sign it with `Utilities/CreateVault/sign.command`, as the README says.
8. Reboot and repeat step 2 of this plan to see whether the fans now start near 40 °C.

**Never use a table made for another card.** It also holds power and voltage limits.

ZeroRPMBuilder is a macOS app that claims to make this table for Navi 21, including a "start 35 °C, stop 30 °C" preset. It is a third-party download and has not been checked or tested here.

### Step 4: if heat isn't the cause

- Check that the card uses separate PCIe power cables from the PSU, not one cable with two plugs, and that they are fully seated.
- Note the PSU model and wattage (still unknown).
- Run macOS with the RX 6600 for a few days. If the crashes stop, the 6900 XT or its power supply is the suspect.

## Still unknown

- macOS shutdown causes and panic logs
- GPU temperature and fan behaviour in macOS at the moment it dies
- PSU model and wattage
- Which macOS version is installed now
- Whether a fan table works on this card in the installed macOS version

## Sources

- [Zero RPM with SoftPowerPlayTable, RX 6600 XT (perez987)](https://github.com/perez987/6600XT-on-macOS-with-PowerPlayTable-on-SSDT-or-config.plist)
- [Disabling Zero RPM on macOS, with the 13.4+ workaround (EliteMacx86)](https://elitemacx86.com/threads/how-to-disable-zero-rpm-fan-mode-in-amd-gpu-on-macos.1392/)
- [Fan curve and overheating on Sonoma, unresolved (InsanelyMac)](https://www.insanelymac.com/forum/topic/358503-gpu-fan-curve-overheating/)
- [ZeroRPMBuilder announcement (Olarila)](https://olarila.com/topic/46304-zerorpmbuilder-amd-rdna2-zero-rpm-and-fan-35-%C2%B0c-solution-for-hackintosh/)
- [RadeonSensor (archived)](https://github.com/aluveitie/RadeonSensor)
