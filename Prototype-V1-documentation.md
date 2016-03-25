# Prototype V1

***

To do a proof of concept and to work out the wrinkles in the stack I have decided to build an Aquaponic system.
I won't go into all the details of the aquaponic system but I will give a detail explanation of the hardware and system design, aswell as guide to understanding how the software works and is put together.

***
The Aquaponic system is built using a tuperware containter with a grow bed on top in raft style. 

 ![aquponic_tuperware_design](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/proto1%20documents/AQUIFER.IO.jpg)


The abstract of the control system is pretty straight forward: probes to collect data and to use as external triggers. Then using relays to control the systems which will actually have any effect on the system; heater, lights, aerator.

![system control](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/designs/control%20system.jpg)

***


#### The system used a custom built micro-controller board:

Built around the Atmega328, using the Arduino Optiboot, using a very standard set up. This core structure is depicted bellow, all additional hardware will interface with this core, including 5v+ and 3.3v+ power.


![basic_ arduino](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/schematics/arduino_base.png)

The additional hardware include; a micro SD card interface, wifi module, physical buttons, and some trusty relays.

* SD card : storing data and storing system state data. (explained later)
* wifi module : transmitting data from the SD card to server and back.
* buttons : power switch ( part of the core schematic), and for manual override of the relays. ie turning things on/off.
* relays : will actually allow the micro-controller to control the A/C system. 


This most basic set up will allow for automation and for the movement and storage of data, which is exactly what we are looking for. 


