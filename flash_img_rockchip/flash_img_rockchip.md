# Flashing Rockchip OS images

Here is the list with the latest OS images:
- https://github.com/omsi-software/img_list

These are .zip archives that contain the .img files required for the installation.

## Tools
- DriverAssitant_v5.1.1 (USB driver): https://drive.omsi-group.com/index.php/s/E8omFn2GN5ofTM3  
- RKDevTool_Release_v2.86 (Rockchip update tool): https://drive.omsi-group.com/index.php/s/E2jGdApQCTNzZSw
- USB-A to USB-A cable to load data onto the device.

## Installation instructions
1. Install the USB driver. 
2. Boot the device in "LOADER" mode by holding the black button at the bottom and inserting the USB cable.  
    <img src="./apollo_gen_2.png" alt="ApolloGen2" height="400" />
    <img src="./spring_gen_2.png" alt="SpringGen2" height="400" />
 
3. Open the RKTool and verify the "LOADER" mode at the bottom. Select the .img file that has been previously downloaded.  
    <img src="./rk_tool_select.png" alt="RKTool step 1" height="400" />
4. Start the update.

    <img src="./rk_tool_update.png" alt="RKTool step 2" height="400" />
After the update completes (Reset Device Success), power on the device — the system will perform the final steps.

## EEPROM configuration (when switching OS)
When switching OS (e.g., Debian/Buildroot → Android) you may need to apply a matching eeprom_config.json for the current hardware. To do this:
1. Put the eeprom_config.json file on a FAT32-formatted USB stick.  
2. Insert the stick into the tablet USB port (Host mode).  
A popup will appear asking to reboot the device.

Eeprom_config collection: https://drive.omsi-group.com/index.php/s/SSqXzgJcmBYZPb8


## Note
- Some devices with bigger screen require more power and the USB it's not enough; keep it connected to an external power source while pressing the "F" button to enter boot mode. 