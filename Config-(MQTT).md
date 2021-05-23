In the config page, it is possible to set the homepage, change the WiFi credentials, the IP connection mode, obtain the device ID, and set the apPass (access point pass).

![](https://github.com/vthayashi/esp8266-esp32-eos/blob/main/figs/config1.PNG)

If no access point pass is set, the system disables the open access point after some minutes.

It is also possible to change the APMode (access point mode), and NTP configurations (servers, interval for syncronization).

The MQTT information (broker, port, and ID) are set in the bottom of the config page.

![](https://github.com/vthayashi/esp8266-esp32-eos/blob/main/figs/config2.PNG)

The IoT module publishes in the <DeviceID>/pub topic, and is subscribed to the <DeviceID>/sub topic.