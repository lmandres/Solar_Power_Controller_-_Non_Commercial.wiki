# Powering on the Assembly

By now, you should have an assembled Solar Power Controller with the code flashed onto the Arduino, a stepper motor shield attached, an LCD display attached on top of that, and an ENC28J60 breakout card wired to the ICSP interface of the assembly.  In addition, stepper motors should be wired into the stepper motor shield, and, depending on the assembly setup, a separate power supply plug is wired to power the stepper motors.

First off, to test that the assembly is working as a unit, power on the assembly by attaching a 12 volt power supply to the Arduino, and a separate 12 volt power supply to the stepper motor shield.  At this point, the stepper motors will be dormant, but the LCD display should display statistics on the setup of the assembly.  This is because, while the time is not set, the elevation is set to 1970-01-01 12:00 midnight GMT at the latitude and longitude programmed into the Arduino.

You can set the time using the web server interface by browsing to:

[http://192.168.0.11/?controlOp=1&year=2020&month=1&day=1&hour=18&minute=0&second=0](http://192.168.0.11/?controlOp=1&year=2020&month=1&day=1&hour=18&minute=0&second=0)