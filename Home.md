Welcome to the ShellyCloudPlugin wiki!

# Description
This plugin makes it possible to use Shelly Devices in Domoticz.

# Features
Currently the following Shelly devices are supported
* Shelly 1
* Shelly PM
* Shelly 1L
* Shelly 2.5 (relay and roller)
* Shelly Motion
* Shelly TRV
* Shelly PlugS
* Shelly Bulb
* Shelly RGBW2 (only Color and White)
* Shelly Dimmer 1/2
* Shelly H&T
* Shelly Smoke
* Shelly Flood sensor
* Shelly Door/Window 2
* Shelly Gas sensor
* Shelly EM
* Shelly 3EM

# Configuration
Beside the "Shelly Door/Window 2" there is no specific configuration needed.
If you want to use the "Shelly Door/Window 2" devices then you have to adjust the following settings in Domoticz and the Shelly Device.
1. Add the "Shelly Door/Window 2"-device in Domoticz
2. Make sure that the IP-address of the "Shelly Door/Window 2" is part of the "Local Networks (no username/password)"-settings
3. Configure the following settings in the Shelly Device. Replace the <...> with your specific settings.
* dark_url: http://< Domoticz IP >:< Domoticz Port >/json.htm?type=command&param=switchlight&idx=< IDX of the Domoticz device >&switchcmd=On
* twilight_url: http://< Domoticz IP >:< Domoticz Port >/json.htm?type=command&param=switchlight&idx=< IDX of the Domoticz device >&switchcmd=On
* close_url: http://< Domoticz IP >:< Domoticz Port >/json.htm?type=command&param=switchlight&idx=< IDX of the Domoticz device >&switchcmd=Off

Wish list
Existing devices:
* Shelly2
* Shelly Plug
* Shelly PlugS
* Shelly i3
* Shelly Button1
* Shelly Vintage
* Shelly Duo
* Shelly Bulb RGBW
* Shelly Sense
* Shelly H&T

General:
* adding multiple Shelly devices as one