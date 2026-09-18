# Flashing the ESP32-based OMSI Board (KIT 40900010)

## Overview
This document describes the steps required to flash firmware onto the OMSI ESP32 board (KIT 40900010).

## Required materials
- CP210x USB Drivers — download v11.6.0: [CP210x Drivers (v11.6.0)](https://drive.omsi-group.com/index.php/s/Cyo757ECd4YZJ22). Check the manufacturer's site for the latest drivers: [Silicon Labs VCP Drivers](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads).
- Flash download tool — download v3.9.11: [Flash Download Tool (v3.9.11)](https://drive.omsi-group.com/index.php/s/fogZwE2QsedFmxE). Official docs: [ESP32 Flash Download Tool](https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html).
- USB cable with a 4-pin female header: [Cable & wiring guide](https://drive.omsi-group.com/index.php/s/iiJdgcaYZZ4qkYx). You can also use any USB cable and wire the 4 pins following the standard color coding: [color coding reference](https://drive.omsi-group.com/index.php/s/Cdn2bNzi2RtzyfJ).

## Preparation
1. Extract all supplied .zip archives to a local directory.
2. Install the USB drivers by running the appropriate installer, for example:

	- `CP210x_Windows_Drivers_v11.6.0/CP210xVCPInstaller_x64.exe`

3. Connect the board to the PC and open Device Manager. A new COM port should appear under "Ports" if the drivers are installed correctly (for example: COM29).

	![COM](./steps/COM_port.png)

## Flashing steps
1. Launch the `flash_download_tool.exe` and select the target board: **ESP32**.

	![Dialog](./steps/dialog.png)

2. In the flashing table add the three required binary files and their start addresses as shown below:

| File                 | Address |
| -------------------- | -------:|
| `bootloader.bin`     | `0x1000` |
| `partition-table.bin`| `0x8000` |
| `firmware.bin`       | `0x10000` |

3. Select the COM port that matches the one shown in Device Manager.

	![app](./steps/app.png)

4. Click **Start**. The flashing process typically takes around 1 minute. When the tool reports success, unplug and replug the USB cable to reboot the device.

## Verification
After reboot, check the first (status) LED on the board to confirm the flashed firmware:

- `CU010019` — Static green
- `CU010020` — Blinking red
- `CU010028` — Blinking yellow
- `CU010034` — Blinking orange

## Troubleshooting
- If no COM port appears: verify drivers were installed and the USB cable/wiring is correct.
- If flashing fails: try a different USB port, close other serial/terminal programs, or restart the flash tool.
- For the latest tools and driver versions, consult the links in the "Required materials" section.