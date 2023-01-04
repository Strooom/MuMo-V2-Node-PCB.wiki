The design has an I2C bus connecting the MCU to sensors and external non-volatile memory.

* BME680 sensor : address 0x76 (SDO pin is tied to GND)
* TSL25911 sensor : address 0x29
* BR24G512 eeprom : address 0x50 (A2 A1 A0 are tied to GND)

The design also features 2 extra 'Grove' I2C connectors, to add extra sensors. Of course you must take care to not create an I2C address conflict in this case.