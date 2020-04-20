## Install Tasmota for Hubitat Elevation (T4HE) App Code
1) Click on the **<> Apps Code** section of your Hubitat Elevation.
2) Click on **New App** button in upper right hand corner.
3) Click on **Import**.
4) Paste this URL into the dialog. `https://raw.githubusercontent.com/markus-li/Hubitat/development/apps/expanded/tasmota-device-manager-expanded.groovy`
5) Click **Import** and click **Overwrite** if prompted.
6) Once the import has completed click on **Save**.
7) Return to the **<> Apps Code** section. It should now include a line like the one shown below to indicate the installation of the App code is complete.
![Tasmota Device Manager Installed](https://github.com/markus-li/Hubitat/wiki/images/t4he-installation-1.jpg)

## Install Tasmota Universal Driver for Hubitat
1) Click on the **<> Drivers Code** section of your Hubitat Elevation.
2) Click on **New Driver** button in upper right hand corner.
3) Click on **Import**.
4) Paste this URL into the dialog. `https://raw.githubusercontent.com/markus-li/Hubitat/development/drivers/expanded/tasmota-universal-parent-expanded.groovy`
5) Click **Import** and click **Overwrite** if prompted.
6) Once the import has completed click **Save**.
7) Return to the **<> Drivers Code** section. It should now include a line like the one shown below to indicate the installation of the Universal Parent driver is complete.
![Universal Parent Driver Installation Complete](https://github.com/markus-li/Hubitat/wiki/images/t4he-installation-2.jpg)

## Installing Tasmota Device Manager
Earlier we installed the code for this software into the HE repository. Now we must install it into production on our Hubitat hub.
1) Click on the **Apps** section of your Hubitat Elevation.
2) Click on **Add User App** button in upper right hand corner.
3) You will see Tasmota Device Manager among the list of available apps to install.
4) Click on **Tasmota Device Manager**
5) The App will be installed and you will see a screen like this when it is finished.

![Tasmota Device Manager Installation Complete](https://github.com/markus-li/Hubitat/wiki/images/t4he-installation-3.jpg)
6) Click on **Done** to finish the install.

## Preparing to Install Tasmota Devices
You have now complete all of the necessary installation steps for **T4HE**. But before we start installing our Tasmota devices there are a few things to consider that will save you some time in the long run.
### Device Naming
All Tasmota devices will have a parent driver and at least one child driver. For example this device is an RGBW bulb.
![Tasmota Device Manager Installation Complete](https://github.com/markus-li/Hubitat/wiki/images/t4he-installation-4.jpg)
A Tasmota device with multiple components will have one child driver for each component.  In this case the device is a power outlet with two independently addressable plugs.
![Tasmota Device Manager Installation Complete](https://github.com/markus-li/Hubitat/wiki/images/t4he-installation-5.jpg)
When you install a new Tasmota device using the Tasmota Device Manager you will be prompted for a name to assign to the device.  The name you provide is assigned to the parent device driver exactly as you enter it. Child devices have the same name with a (1), (2) etc. appended. The parent name is also then applied to the Tasmota device as the friendly name but is subject to a 32 character limit.

![Tasmota Device Manager Installation Complete](https://github.com/markus-li/Hubitat/wiki/images/t4he-installation-6.jpg)

Before you start naming devices consider how you would like things to be grouped in the device list as well as in the various HE device pickers. If you have used room names in many of your other devices you probably want to continue doing that so that all “Kitchen” devices will be listed sequentially for example.

### AutoDiscovery
Tasmota Device Manager supports Autodiscover of Tasmota devices on the network using the SSDP protocol.  For this to work you must enable Hue Bridge emulation in Tasmota. You can do this by going to the device's web interface by typing its IP address in a web browser and then going to the "Configuration" and then "Configure Other" menus. If you have installed Tasmota with Hubitat enhancements this will be automatically enabled.

![Tasmota Device Manager Installation Complete](https://github.com/markus-li/Hubitat/wiki/images/t4he-installation-7.jpg)

Changing the emulation setting will cause the device to reboot.  
### Device TimeZone
All Tasmota devices will automatically have their TimeZone configured to match the Hubitat hub.  This ensures that power stats for “Today” or “yesterday” reflect local time vs UTC time. This is also convenient when observing Console messages on the Tasmota webpage. 

***
## [--> Continue to Installing Tasmota Devices into Hubitat Elevation](https://github.com/markus-li/Hubitat/wiki/Installing-Tasmota-Devices-into-Hubitat-Elevation)
***








