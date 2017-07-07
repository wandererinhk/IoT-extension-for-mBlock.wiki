This Wiki page will give more information on the extension's features and points to note when using this extension

Please read this pages carefully before actual usage.

## Features:
* Use AT commands to config your flashed Me Wifi Module
* Upload customized data to thingspeak.com
* Trigger IFTTT events through maker.ifttt.com
* Get weather info from OpenWeatherMap.com (Suggested to use on Auriga only)

## Points to note:
* **IMPORTANT: must add a "\\" after SSID and Password in the "Connect to AP" block!**
* The Me Wifi Module used must be flashed with suitable firmware. **Factory firmware will not work**
	* Tested and built for AT version 0.9.2.2
	* Since the ESP8266 chip on Me Wifi Module has only 512 KB of flash memory, cannot use more up-to-date firmware		
	* User may flash the firmware using a USB to TTL adapter
	* User can also use flashed Wifi Module in "IoT WiFi Module Set" sold by Makeblock HK
* This extension only works on Arduino mode
* This extension use quite a lot of memory, may leads to unstable performance (especially mBot and Orion)
	* mCore/Orion/Uno : 2056 bytes of SRAM
		* Tested with 2 variables in maximum (successfully uploaded)
	* Auriga/MegaPi/Mega: 8192 bytes of SRAM
* You must use the block "attach Wifi module" in your code before uploading/downloading data
* You must connect to AP before sending or getting any message through internet
* The proper way to verify if this extension works is through desired web service (i.e. check if data uploaded to thingspeak.com / triggered event in IFTTT)
* I have no guarantee on the performance and reliability of this extension. Unexpected behavior may occur (e.g. overflow, internet connection issue)