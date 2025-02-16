The idea to build standardized approach of sensor-box hub emerged while building home automation system.
I needed to connect many devices over MQTT to some control system. I used Cayenne platform and mix of devices - Arduino, ESP8266, RPI.
After I managed to connect ventilation system, power meters, temperature logging, air quality monitors I quickly discovered that it is not the way to go.  Each time I needed a breadboard, wires, modules and custom enclosure.
So I decided to re-make the approach that I developed years ago. At that time I wanted to have everything in one box with ability to connect several sensors, with auto-detection, as well as various communication channels - WiFi, GPRS, Ethernet, 433MHz. Plus various power supplies including DC, PoE, 230V AC. Plus multiple user interfaces including LCD, keyboard, extension connector.
In the meantime I moved to ESP Home project and all new boards are compatible with it.

The device became very costly and too complex for some simple tasks.
So let's reinvent it.
Features I'd like to have:\
* support for Home Assistant/ESP Home without writing c code, just Yaml configuration
* low cost, well below 20$ per module
* modular approach to be able to serve both simple and complex approaches
* 2 categories of modules: addressed SPI where no SW is needed for module, only Yaml configuration; Modbus with Arduino software for MCU and direct HA access
* really tiny - want to pack it to constrained area like crowded fuse box in my house
* ability to read many sensors like: humidity, temperature, power meter, air quality, distance, AC voltage, MODBUS
* ability to control devices like: relays, PWM, voltage, MODBUS, CAN
* automatic configuration - connection of a sensor or transducer causes automatic update of mobile app and web interface.
* compatibility with web service via MQTT protocol. 
* usage of existing web and mobile app software.
* Wifi, Ethernet and BT interfaces. I don't trust WiFi. For many critical applications Ethernet cable is a must.
* Optional GPRS connectivity
* LoRa connectivity
* single CPU approach - lack of inter-cpu communication, single software to maintain
* low power consumption. RPI-grade device power consumption is far too much. Single device is OK, but if you install them in tens of places it becomes an overkill cause the system that was meant to save power consumes more than is able to save. Even tiny wifi devices consume at least 2W of power...
* supply via POE,DC, USB or battery

###  Modular SensorBox
Below is a drawing of the modular system I designed. It is still in development process but critical parts were verified using Arduino-style modules or breadboards or reused from other working designs. For some of them ESP Home yaml configuration is available.
Several aspects and design choices were described in the issues.
Example configuration with Ethernet POE; 8 channel 12bit ADC, 16 channel PWM, 2 energy meters and voltage tranducers

![](https://private-user-images.githubusercontent.com/4325054/413609782-10f4e8f3-ed18-462f-b5fc-bcd635c84641.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mzk3MDQ5MzcsIm5iZiI6MTczOTcwNDYzNywicGF0aCI6Ii80MzI1MDU0LzQxMzYwOTc4Mi0xMGY0ZThmMy1lZDE4LTQ2MmYtYjVmYy1iY2Q2MzVjODQ2NDEuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDIxNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTAyMTZUMTExNzE3WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NjdlMWNmMzBkNDZiNGMzNjI5ZmUwYWRmMzg2NmEyZWQxMjAwOGQ5ZjdhNzIyYmI3ZmU5NjQ1YzMzYmQ0N2M3NCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.thUvAvpZTeboIAx8uBoBhYnOGp5yyuu_bhnOVjPSsmQ)

Two example configurations are shown below:

![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/SensorBox.PNG)

![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/SensorBox-side.png)



![](https://scontent-waw1-1.xx.fbcdn.net/v/t1.0-9/61461034_10219112045380877_2341158296200675328_n.jpg?_nc_cat=111&_nc_ht=scontent-waw1-1.xx&oh=625ce913311df37d1d430bdf97c04f18&oe=5D52FE5F)


###  Development status

| Board name    |  HW status         |  SW status       | Next activity |
| ------------- |  --------------    | --------------   | --------------|
| [ESP32 base module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#esp32-hub) | v1.1 | EH/HA running | -- |
| [Ethernet PHY for ESP32 base module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub) | v1.1 | EH/HA running  | -- |
| [Arduno M0 compatible base module with Ethernet , 1-Wire and RS485](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#m0-arm-hub) | v1.0 | MQTT running | still needs tests |
| [PoE for Ethernet PHY](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#poe-supply) | v1.0 | works, no SW needed | -- |
| [Single channel power meter that can be extended to any number of channels](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#energy-meter) | [verified in HW](https://github.com/gkasprow/Sensor-Box/issues/2), | Cayenne running | replaced by 3 channel version |
| [GPRS connectivity](https://github.com/gkasprow/Sensor-Box/wiki/Wireless-communication#gprs) | v1.0 | -- | needs tests |
| [AC power input module](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#ac-power-supply) | v1.0 |  works, no SW needed | -- |
| [DC power input module](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#dc-power-supply) | v1.0 |  works, no SW needed | -- |
| [Relay and analog IO module](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-relay) |  v1.0 | HA support |  |
| [Simple IO module with I2C, RS485 and 1-WIRE as extension for ESP32 module](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#simple-io) | v1.0 | -- |  |
| [Smart IO module with I2C, 1-Wire, analog inputs, analog outputs, digital inputs, digital outputs](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-io) | v1.0 | -- |  |
| [Smart CAN module supporting wall light switch](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-can-io-module) | v1.0  | [hapcanuino ](https://github.com/Onixarts/Hapcanuino) running |  |
| [Linux Hub module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#linux-hub) | v1.0 | -- |  |
| [Backup LiOn module](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#battery-backup) | v1.0 | no SW | v1.1 needed |
| [LoRa base module](https://github.com/gkasprow/Sensor-Box/wiki/Wireless-communication#lora) | v1.0 | -- |  |
| [Air quality Sensor module](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#air-quality-sensor-can-io-module) | v1.0 | -- |  |
| Sensor_Box_BMS | [v1.0](https://github.com/gkasprow/Sensor-Box/issues/18) | works with EH/HA | v1.1   |
| Sensor_Box_RGB_CTRL | v1.0, debugging | -- |  v1.1  |
| Sensor_Box_Power_Meter_3PH | v1.0, debugging | RnD |  v1.1  |
| Sensor_Box_PWM_DRV | [v1.0](https://github.com/gkasprow/Sensor-Box/issues/23)  | works via lambda |  v1.1  |
| Sensor_Box_Power_Meter_VT | v1.0, debugging | no SW needed |  |
| Temp_Sensor_PWM_DRV | v1.0 | PID SW development | v1.1 |  |
| Sensor_Box_ADC | [v1.0](https://github.com/gkasprow/Sensor-Box/issues/22) | works with EH/HA | v1.1 |
| Sensor_Box_PWM_DRV_slow | PCB done | RnD |  |



- LCD module
- Humidity, temperature and pressure sensors module, at the moment they can be connected to general purpose IO modules.

###  Development history

Here is the device described at the beginning of the Wiki.
![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/sensor_Starion.PNG)
![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/20171202_151615.jpg)

However very first version was meant to be portable and it was master thesis of my student - here is the project and the   [documentaiton](https://www.ohwr.org/projects/hmt-3cha/wiki/wiki)

Then I needed multichannel temperature logger with Ethernet access. So I used 16 low cost KTY18 sensors with AFE based on general purpose opamps + 10 bit ADC + embedded Linux single-board computer. The sensors required time-consuming calibration and I was not happy with such approach. The sensors were cheap but needed lots of work prior using them.
Some render...
![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/16ch_tempmeter.PNG)

Yet another device was built as a Bachelor thesis of my student, Michal Krzeminski. It was portable temperature logger that cooperates with any type of resistive sensors. It supports up to 15 channels. Results are logged to the SD card. Initial application was temperature tests of enclosed PCB where miniature PT100 sensors were used.
![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/MK_logger.PNG)

Altium sources of the devices described above are [here](https://github.com/gkasprow/Sensor-Box/tree/master/Sensor_Box_Hardware/OLD_designs)





