The MuMo uses a USB connector for several reasons:
* to provide power to recharge the battery
* to connect the unit to a computer and be able to
  - read the saved measurement data
  - configure the unit's parameters and network settings
  - upgrade the firmware
  - view the logging output

As the EU decided to standardize on USB-C for mobile phones, I decided to follow this and also provide a USB-C connector

Initially I selected a GCT4085 connector, but I had several problems in making the design easy to manufacture:
* the pins are rather short, and so the PCB cannot be standard 1.55mm thick, but needs to be rather 1mm thick. This makes it non-standard.
* the pads for the pins have a clearance of only 0.15mm, which is also making it more difficult to manufacture. 

So I finally replaced it with a Molex SMT.