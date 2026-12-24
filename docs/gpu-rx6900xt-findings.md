# RX 6900 XT: crash and fan findings

Written 2026-12-23 from Windows 11 on the same PC, to continue from macOS.
This started as a report and a plan. **On 2026-12-24 the plan was carried out in macOS; the results are in [Results from macOS](#results-from-macos-2026-12-24).**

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
- At the time of writing (12-23) the GPU's DeviceProperties held one entry, `CFG,CFG_USE_AGDC`, and **no fan or PowerPlay setting**, so macOS used the card's defaults. A `PP_PhmSoftPowerPlayTable` entry was added on 12-24, see the results below.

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

## Results from macOS (2026-12-24)

Done on macOS 26.4.1 (build 25E253), the same PC, the RX 6900 XT in the slot. All readings come from the AMD driver's `PerformanceStatistics` in the I/O registry (`ioreg -r -c IOAccelerator`), logged every 5 seconds. The driver refreshes these values only every few minutes, so the logs miss short spikes.

### Step 1: why it shuts off

- **Measured:** no kernel panic reports at all. The log's "Previous shutdown cause" is `5` (normal) at every boot, including boots that followed a hang, so it tells nothing here (the SMC is emulated by VirtualSMC).
- **Measured:** the card produces **GPU Reset** reports (`/Library/Logs/DiagnosticReports/Kernel_*.gpuRestart`, driver `AMDRadeonX6000_AMDNavi21GraphicsAccelerator`). Before the fan table, on 12-23, there were two bursts of 6 and 8 reports about **48-60 seconds after boot, with the card cold** (restart channels `VMPT`, `SDMA0`, `GFX`). The boots at 23:27, 23:40 and 23:54 each ended without a clean shutdown record.
- **Reported:** screen goes black and the power button has to be held; once, the fans went to 100% after the screen went blank.

### What the stock table says

Read with `upp` from `RX6900XT-stock-power-table.bin` (checksum matches the one above):

| Field | Stock |
|---|---|
| `FanZeroRpmEnable` | 1 |
| `FanStopTemp` / `FanStartTemp` | 55 / 70 °C |
| `FanPwmMin` | 25 |
| `FanTargetTemperature` | 95 °C |
| `FanAcousticLimitRpm` | 1650 (of `FanMaximumRpm` 3300) |
| `SocketPowerLimitAc` / `Dc` | 255 W (allowed range -10% to +15%) |

The table holds only the limits of the five-point fan curve, not the curve itself, so the Windows curve cannot be copied over. The card's controller works toward the target temperature instead.

### What was applied

The edited table was made with `upp` (sibradzic/upp, not MorePowerTool), inserted into `config.plist` as text under the GPU path `PciRoot(0x0)/Pci(0x1,0x0)/Pci(0x0,0x0)/Pci(0x0,0x0)/Pci(0x0,0x0)` (PlistBuddy's `Import` did not work with that key), and the vault was re-signed. macOS loaded it each time (the entry shows up on the GPU node). Final values: Zero RPM off, start/stop 40/35 °C, target 60 °C, fan cap 3300 RPM, power limit 230 W. Nothing else in the table was changed.

### Test runs

All with the same table family; each row is one boot.

| Run | Target / cap / power limit | Load | Result |
|---|---|---|---|
| 1 | 95 °C / 1650 / 255 W (Zero RPM off, 40/35 only) | idle, then Victoria 3 | idle 44 °C, 484 RPM (14%). Under load 71 °C, 881 RPM (26%), 260 W. No reset in the window |
| 2 | 75 °C / 3300 / 255 W | Victoria 3 | 77 °C and 288-337 W for about 55 s with the fans at only 596 RPM (18%), then **GPU Reset** (`GFX`) at 00:38:18. Fans 67%, then 57% at 54 °C afterwards |
| 3 | 60 °C / 3300 / 230 W | Victoria 3 | 77 °C with the fans at 2007 RPM (60%) and rising, then **GPU Reset** (`GFX`) at 00:47:12. Fans 87% afterwards |
| 3b | same, no reboot after the reset | Baldur's Gate 3, about 20 min | fans stuck at 2850 RPM (86%) whatever the temperature (recovery state, see below). 64-68 °C, readings up to **356 W**, no reset |
| 4 | same, fresh boot | Baldur's Gate 3, about 8 min | idle 14%; under load 65 °C, 2872 RPM (87%), 307 W. No reset |

### Conclusions

- **Measured:** the fan table works on this card, Tahoe 26.4.1. At idle the fans run at about 480 RPM (14%) from 44 to 58 °C, then go to about 87% under full load at 65 °C. In Baldur's Gate 3 the card held 62-68 °C under full load.
- **Not proven:** that Zero RPM *off* itself is honoured. The idle temperature never went below the 40 °C start value, so the fans would have been running anyway.
- **Measured:** after any GPU reset the card stays in a recovery state until reboot: fans around 57-87% whatever the temperature, and the game's picture stays frozen while its sound keeps playing. Reboot after every reset before testing anything.
- **Not confirmed:** the 230 W limit. Readings reached 307-356 W under load, so it may not be honoured, or "Total Power" counts more than the socket limit.
- **Victoria 3 hung the GPU twice, both times about a minute after the card reached 77 °C, with the fans still catching up.** Baldur's Gate 3 ran cleanly at 62-68 °C. That fits heat or a fast temperature spike, but it also fits Victoria 3 (Vulkan, `--vulkan` in its launch line) being a heavy path for this card on macOS; the data cannot separate them. The reset bursts right after boot, with the card cold, are not heat. The owner also saw flickering squares in Victoria 3 months earlier.
- **Not tested:** the RX 6600 swap (step 4). The owner found that card too slow to use. PSU model, wattage and cable layout are still unchecked.

On 12-24 the owner decided not to play Victoria 3 on macOS. The machine has been stable without games since the table was added (about 35 minutes of observation when this was written, so not conclusive).

### Files

The edited power tables are not in this repo: only the final one is embedded in `EFI/OC/config.plist` (commit `c1f9346`, SMBIOS identity fields blank). The logger used for the runs was a read-only shell script around the `ioreg` command above.

## Still unknown

- Whether the boot-time GPU resets come back (none were seen after the table was added, but only a few boots were tested)
- Whether heat, the power supply, or the macOS driver causes the Victoria 3 hang
- Whether the 230 W power limit is honoured
- Whether Zero RPM off is honoured at temperatures below the start value
- PSU model and wattage

## Sources

- [Zero RPM with SoftPowerPlayTable, RX 6600 XT (perez987)](https://github.com/perez987/6600XT-on-macOS-with-PowerPlayTable-on-SSDT-or-config.plist)
- [Disabling Zero RPM on macOS, with the 13.4+ workaround (EliteMacx86)](https://elitemacx86.com/threads/how-to-disable-zero-rpm-fan-mode-in-amd-gpu-on-macos.1392/)
- [Fan curve and overheating on Sonoma, unresolved (InsanelyMac)](https://www.insanelymac.com/forum/topic/358503-gpu-fan-curve-overheating/)
- [ZeroRPMBuilder announcement (Olarila)](https://olarila.com/topic/46304-zerorpmbuilder-amd-rdna2-zero-rpm-and-fan-35-%C2%B0c-solution-for-hackintosh/)
- [RadeonSensor (archived)](https://github.com/aluveitie/RadeonSensor)
