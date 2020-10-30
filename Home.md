Welcome to the ShellyCloudPlugin wiki!

# Description
This plugin makes it possible to use Shelly Devices in Domoticz.

# Features
Currently the following Shelly devices are supported
* Shelly 1
* Shelly PM
* Shelly 2.5 (relay and roller)
* Shelly Dimmer
* Shelly RBGW2 (Color and white)
* Shelly Bulb
* Shelly Door/Window 2
* Shelly PlugS

# Configuration
Beside the "Shelly Door/Window 2" there is no specific configuration needed.
If you want to use the "Shelly Door/Window 2" devices then you have to adjust the following settings in Domoticz and the Shelly Device.
1. Add the "Shelly Door/Window 2"-device in Domoticz
2. Make sure that the IP-address of the "Shelly Door/Window 2" is part of the "Local Networks (no username/password)"-settings
3. Configure the following settings in the Shelly Device. Between the <...> you can fill in your specific settings.
* dark_url: http://<Domoticz IP>:<Domoticz Port>/json.htm?type=command&param=switchlight&idx=<IDX of the Domoticz device>&switchcmd=On
* twilight_url: http://<Domoticz IP>:<Domoticz Port>/json.htm?type=command&param=switchlight&idx=<IDX of the Domoticz device>&switchcmd=On
* close_url: http://<Domoticz IP>:<Domoticz Port>/json.htm?type=command&param=switchlight&idx=<IDX of the Domoticz device>&switchcmd=Off

# Wish list
* Existing devices:
** Shelly 2.5  - shutter functionality
** Shelly RGBW2 - white functionality (including changing device type)
** Shelly Door/Window 2 - Battery functionality
* New devices
** Shelly Gas
** Shelly Smoke
** Shelly Button
* adding multiple Shelly devices as one