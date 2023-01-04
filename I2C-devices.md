The design has an I2C bus connecting the MCU to sensors and external non-volatile memory.

* BME680 sensor : address 0x76 (SDO pin is tied to GND)
* TSL25911 sensor : address 0x29
* BR24G512 eeprom : address 0x50 (A2 A1 A0 are tied to GND)

The design also features 2 extra 'Grove' I2C connectors, to add extra sensors. Of course you must take care to not create an I2C address conflict in this case.

Why did we add an external eeprom, when the STM32 already can store data in its flash ?
* we want this data to be retained even when doing firmware upgrades of the MCU. The idea is to store the keys that identify this unit (LoRaWAN keys, etc) in the external memory so we can have a standard firmware image.
* the flash of the MCU has 'only' 10.000 erase cycles, whereas an external eeprom has 10.000.000 cycles.