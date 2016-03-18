# Prototype V1

***

To do a proof of concept and to work out the wrinkles in the stack I have decided to build an Aquaponic system.
I won't go into all the details of the aquaponic system but I will give a detail explanation of the hardware and system design, aswell as guide to understanding how the software works and is put together.

***
The Aquaponic system is built using a tuperware containter with a grow bed on top in raft style. 

 ![aquponic_tuperware_design](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/aquaponics_test_system.jpg)


The abstract of the control system is pretty straight forward: probes to collect data and to use as external triggers. Then using relays to control the systems which will actually have any effect on the system; heater, lights, aerator.

![system control](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/designs/control%20system.jpg)

***


#### The system used a custom built micro-controller board:

This is the most basic system is a ATmega328 with Arduino Optiboot, a crystal, 5v and 3.3v regulators, and a reset button. This will be the backbone the micro-controller. All hardware will be added to it, and all programming will be done to the ATmega328.

![basic_ arduino](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/schematics/arduino_base.png)
