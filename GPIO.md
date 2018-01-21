The General Purpose Input-Output of the Raspberry Pi 3 model B is composed of 26 pins. <br>
From the Raspberry Pi [documentation](https://www.raspberrypi.org/documentation/hardware/raspberrypi/gpio/README.md):
GPIO pins can be configured as either general-purpose input, general-purpose output or as one of up to 6 special alternate settings, the functions of which are pin-dependent. <br>
The chip integrated in the Raspberry Pi 3 is the BCM2835 Briadcom chip, you can find [here](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/BCM2835-ARM-Peripherals.pdf) the peripheral specification.

To better understand how to work with the GPIO, we first made a program in C that exploits functions of [WiringPi](http://wiringpi.com/), a GPIO Interface library for the Raspberry Pi. We looked to the source code of the library to see in detail which steps have to be done to enter the memory and manage the GPIO. 