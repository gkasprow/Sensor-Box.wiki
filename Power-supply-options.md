The SensorBox system was designed to support various supply options.
The basic supply channel is USB - each Hub can be supplied via USB charger. 1A wall wart does the job. However it delivers only 5V, while some peripheral modules may need 12V, i.e. relay modules and 0-10V analog outputs.
For this purpose, several other options were prepared. All power supply options can be combined and used as redundant supply system when needed.

## PoE supply
The module is based on Silabs PD chip. It supports up to 13W power and was already verified in original SensorBox design descried in [Wiki](https://github.com/gkasprow/Sensor-Box/wiki). The PoE circuit gets the power from either ARM Hub or ESP-32 Ethernet PHY module and converts it to 12V. On-board synchronous converter further converts it to 5V rail. Max current capability is 3A@5V.
![PoE Supply](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/PoE.png)

## DC power supply
This is simple module that accepts regulated 12V and down-converts it to 5V,3A using synchronous buck converter. Input is protected against transients and negative polarity with TVS and PTC fuse
![DC Supply](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/DC_IN.png)

## AC power supply
This module is based on popular, certified 10W MeanWell SMPS module. The SMPS module delivers 12V wich is then down-regulated using synchronous buck covnerter. Max current capability is 2A@5V. It is limited by max power of the SMPS module.
![DC Supply](https://raw.githubusercontent.com/wiki/gkasprow/Sensor-Box/pics/AC_IN.png)



