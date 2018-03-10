The idea to build standardized approach of sensor-box hub emerged while building home automation system.
I needed to connect many devices over MQTT to some control system. I used Cayenne platform and mix of devices - Arduino, ESP8266, RPI.
After I managed to connect ventilation system, power meters, temperature logging, air quality monitors I quickly discovered that it is not the way to go.  Each time I needed a breadboard, wires, modules and custom enclosure.
So I decided to re-make the approach that I developed years ago. At that time I wanted to have everything in one box with ability to connect several sensors, with auto-detection, as well as various communication channels - WiFi, GPRS, Ethernet, 433MHz. Plus various power supplies including DC, PoE, 230V AC. Plus multiple user interfaces including LCD, keyboard, extension connector.

The device became very costly and too complex for some simple tasks.
So let's reinvent it.
Features I'd like to have:
* low cost, well below 20$ per module
* modular approach to be able to serve both simple and complex approaches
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
* low power consumption. RPI-grade device power consumption is far too much. Single device is OK, but if you install them in tens of places it becomes an overkill cause the system that was meant to save power consumes more than is able to save.
* configuration via webpage or app
* supply via POE,DC, USB or battery

###  Modular SensorBox
Below is a drawing of the modular system I designed. It is still in development process but critical parts were verified using Arduino-style modules or breadboards or reused from other working designs.
Several aspects and design choices were described in the issues.
Two example configurations are shown below:

![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/SensorBox.PNG)

![Sensor_Station](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/SensorBox-side.png)


So far following modules were designed:
* [ESP32 base module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#esp32-hub)
* [Ethernet PHY for ESP32 base module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub)
* [Arduno M0 compatible base module with Ethernet , 1-Wire and RS485](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#m0-arm-hub)
* [PoE for Ethernet PHY](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#poe-supply)
* [Single channel power meter that can be extended to any number of channels](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#energy-meter)
* [GPRS connectivity](https://github.com/gkasprow/Sensor-Box/wiki/Wireless-communication#gprs)
* [AC power input module](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#ac-power-supply)
* [DC power input module](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#dc-power-supply)
* [Relay and analog IO module](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-relay)
* [Simple IO module with I2C, RS485 and 1-WIRE as extension for ESP32 module](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#simple-io)
* [Smart IO module with I2C, 1-Wire, analog inputs, analog outputs, digital inputs, digital outputs](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-io)
* [Smart CAN module supporting wall light switch](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-can-io-module)
* [Linux Hub module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#linux-hub)


Planned:
- [LoRa base module](https://github.com/gkasprow/Sensor-Box/wiki/Wireless-communication#lora)
- LiFePo backup power module
- LCD module
- Humidity, temperature and pressure sensors module, at the moment they can be connected to general purpose IO modules.

###  Development status
Module
| Board name    |  HW status         |  SW status       | Next activity |
| ------------- |  --------------    | --------------   | --------------|
| [ESP32 base module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#esp32-hub) | assembled in various configurations and tested, schematics done | Cayenne running | PCB routing |
| [Ethernet PHY for ESP32 base module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub) | verified on devkit, schematics done | [verified connectivity](https://github.com/gkasprow/Sensor-Box/issues/1) | PCB routing |
| [Arduno M0 compatible base module with Ethernet , 1-Wire and RS485](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#m0-arm-hub) | verified on Arduino M0 and RS485 module, schematics done | Cayenne running | PCB routing |
| [PoE for Ethernet PHY](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#poe-supply) | [verified in HW](https://github.com/gkasprow/Sensor-Box/wiki#modular-sensorbox), schematics done | no SW | PCB routing |
| [Single channel power meter that can be extended to any number of channels](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#energy-meter) | [verified in HW](https://github.com/gkasprow/Sensor-Box/issues/2), schematics done | Cayenne running | PCB routing |
| [GPRS connectivity](https://github.com/gkasprow/Sensor-Box/wiki/Wireless-communication#gprs) | partially verified, schematics done | | PCB routing |
| [AC power input module](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#ac-power-supply), schematics done | | no SW | PCB routing |
| [DC power input module](https://github.com/gkasprow/Sensor-Box/wiki/Power-supply-options#dc-power-supply), schematics done | [verified in HW](https://github.com/gkasprow/Sensor-Box/issues/2) | no SW | PCB routing |
| [Relay and analog IO module](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-relay) | | schematics done | PCB routing |
| [Simple IO module with I2C, RS485 and 1-WIRE as extension for ESP32 module](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#simple-io) | schematics done | no SW | PCB routing |
| [Smart IO module with I2C, 1-Wire, analog inputs, analog outputs, digital inputs, digital outputs](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-io) | schematics done| | PCB routing |
| [Smart CAN module supporting wall light switch](https://github.com/gkasprow/Sensor-Box/wiki/Input---Output-and-Meter-modules#smart-can-io-module) | verified with Arduino ProMicro and CAN adaper board, schematics done | [hapcanuino running](https://github.com/Onixarts/Hapcanuino) | PCB routing |
| [Linux Hub module](https://github.com/gkasprow/Sensor-Box/wiki/SensorBox-Hub#linux-hub) | Orange Pi module arrived, schematics done | | PCB routing |
| Backup LiOn module | [verified in HW](https://github.com/gkasprow/Sensor-Box/wiki#modular-sensorbox) | no SW | schematics |
| LoRa module | modules and router arrived | | schematics |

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





