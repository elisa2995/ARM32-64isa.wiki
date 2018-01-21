The General Purpose Input-Output of the Raspberry Pi 3 model B is composed of 26 pins. <br>
From the Raspberry Pi [documentation](https://www.raspberrypi.org/documentation/hardware/raspberrypi/gpio/README.md):
GPIO pins can be configured as either general-purpose input, general-purpose output or as one of up to 6 special alternate settings, the functions of which are pin-dependent. <br>
The chip integrated in the Raspberry Pi 3 is the BCM2835 Briadcom chip, you can find [here](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/BCM2835-ARM-Peripherals.pdf) at page 89 the peripheral specification.

To better understand how to work with the GPIO, we run, both in [32 bit](https://github.com/elisa2995/ARM32-64isa/blob/master/32bit/GPIO/01_BlinkLED/cLED/LED.c) and [64 bit](https://github.com/elisa2995/ARM32-64isa/blob/master/64bit/GPIO/01_BlinkLED/cLED/LED.c), a program in C that exploits functions of [WiringPi](http://wiringpi.com/), a GPIO Interface library for the Raspberry Pi. We looked to the source code of the library to see in detail which steps have to be done to enter the memory and manage the GPIO. <br>

Then we focused our attention to how manage the GPIO from assembly and we receive a big help from the book "Introduction to Computer Organization, ARM Assembly Language Using the Raspberry Pi" by Robert G. Plantz. You can find [here](http://bob.cs.sonoma.edu/IntroCompOrg-RPi/chp-gpio.html) the part about the GPIO.

We created different programs that uses the GPIO:
* [BlinkLED](): simple program that configures a pin as output and blinks a LED connected to it.
* [Button](): simple program that configures a pin as input and counts how many times a button connected to the pin is pressed.
* [ButtonLED](): it combines the two previous programs, blinking a LED when a button is pressed.
* [Distance](): program that interacts with an ultrasound distance sensor and tells the user if an object has been detected.
* [DistanceTimer](): programs that integrates the previous one, exploiting the functionalities of the System Timer of the GPIO (see Broadcom peripheral specification, page 172) to calculate the distance at which an object is detected.




