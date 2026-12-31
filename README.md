# Marlin 3D Printer Firmware

<img align="right" width=175 src="buildroot/share/pixmaps/logo/marlin-250.png" />

Custom Marlin version, customized for Ender 3 Pro with dual Z-axis

## Building Marlin 2.0

To build marlin you'll need arduino IDE or PlatformIO [Arduino IDE 1.8.8 or newer](https://www.arduino.cc/en/main/software) or [PlatformIO](http://docs.platformio.org/en/latest/ide.html#platformio-ide)

### Building with PlatformIO

1. Open the `platformio.ini` file and select the correct board for your printer.
2. Use Auto Build Marlin
3. Click the checkmark (✓) icon on the bottom blue status bar (or press Ctrl+Alt+B) to build the firmware. Wait for the terminal to finish with [SUCCESS] in green.
4. Locate the compiled file inside your Marlin project folder at:
   .pio\build\STM32F103RC_btt\firmware.bin
5. Format a microSD card (8 GB or 16 GB works best) as FAT32, and copy firmware.bin onto the root of the card (keep the exact filename firmware.bin).
6. Power off the Ender 3 Pro, insert the microSD card into the SKR Mini E3 V2 mainboard slot (not the LCD slot), and power on the printer.
7. The screen will stay blank for 10–15 seconds while flashing, then boot into Marlin.
8. Put the microSD card back in your PC—if firmware.bin was renamed to FIRMWARE.CUR, the flash succeeded.

# Printer Calibration Procedures

## Bed leveling to X-Gantry Calibration (dual Z screw)

1. Clean nozzle
2. Reset Z-offset to 0.00 `Configuration` -> `Probe Z-offset`
3. Level bed corners (run level bed corners from LCD menu, or manually using move menu).
   If manually, use a piece of paper to check the distance between the nozzle and the bed. The paper should be able to move with slight resistance.
4. Move nozzle to center of bed (Auto Home) and check distance with paper.
5. Save settings to EEPROM `Configuration` -> `Store Settings`
6. Run auto bed leveling (G29). Store settings after completion.

## X-Gantry Calibration (only needed if you have dual Z-axis and no sync belt or separate driver for each Z-axis)

1. Move print head to center of bed.
2. Grab a ruler or caliper and measure the distance from top of the x-gantry to the top of the printer frame or the bottom frame. DO NOT USE BED AS REFERENCE, as the bed may not be level.
3. Rerun auto bed leveling (G29).

Bed leveling screws:

- Front Left: 3.25 turns
- Front Right: 0.75 turns
- Back Left: 2.5 turns
- Back Right: 3 turns

## Z Probe Offsets

Z Probe Offset: -00.530
Z Probe Offset 2: -02.250
Z Probe Offset 3: -02.135

Z Probe Offset after x-gantry calibration: -00.650
Z Probe Offset 2 after x-gantry calibration: -02.215

## Z Probe Offsets

30.12.26: -01.925

31.12.26: Full metal hotend, -02.550

## Acceleration and Jerk Settings

Max Speed Z: 10 mm/s
Max Acceleration Z: 100 mm/s²

E-Steps: 138.8 mm

Pressure Advance: 0.80
