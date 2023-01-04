The STM32WLE5 embedded into the LoRa-E5 module does not support USB in hardware.
Also, when MCU's go into sleep (to save battery power), USB is difficult, as the connection is lost during power down.

So in order to be able to do some easy logging via serial, I added a CP2102N.
It is powered from the USB 5V, so it will not consume battery power. 

The STM32 can detect the presence of the USB via a GPIO - VBUS. Only when there is USB it will use the serial to send out data. Otherwise it will disable the peripheral and related pins to save power.