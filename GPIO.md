The General Purpose Input-Output of the Raspberry Pi 3 model B is composed of 26 pins. <br>
From the Raspberry Pi [documentation](https://www.raspberrypi.org/documentation/hardware/raspberrypi/gpio/README.md):
GPIO pins can be configured as either general-purpose input, general-purpose output or as one of up to 6 special alternate settings, the functions of which are pin-dependent. <br>
The chip integrated in the Raspberry Pi 3 is the BCM2835 Broadcom chip, you can find [here](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/BCM2835-ARM-Peripherals.pdf) (at page 89) the peripheral specification.

To better understand how to work with the GPIO, we run, both in [32 bit](https://github.com/elisa2995/ARM32-64isa/blob/master/32bit/GPIO/01_BlinkLED/cLED/LED.c) and [64 bit](https://github.com/elisa2995/ARM32-64isa/blob/master/64bit/GPIO/01_BlinkLED/cLED/LED.c), a program in C that exploits functions of [WiringPi](http://wiringpi.com/), a GPIO Interface library for the Raspberry Pi. We looked to the source code of the library to see in detail which steps have to be done to enter the memory and manage the GPIO. <br>

Then we focused our attention on how to manage the GPIO using ARM Assembly and we received a big help from the book "Introduction to Computer Organization, ARM Assembly Language Using the Raspberry Pi" by Robert G. Plantz. You can find [here](http://bob.cs.sonoma.edu/IntroCompOrg-RPi/chp-gpio.html) the part about the GPIO.
From it we learnt how the memory access works and how to configure and use GPIO pins in ARM Assembly.

<h3>Memory access</h3>
Direct accessing of the peripheral address space is not possible from an application program. Linux provides  <code>/dev/mem</code>, a character device file that is an image of the main memory of the computer. It's not safe to enter and make changes to this file, because you can touch every portion of the memory, not only the one regarding the GPIO, so it's possible to enter it only as <code>root</code>. In Raspbian there is a device file called <code>/dev/gpiomem</code> that allows you to enter only the GPIO portion of the memory and so it can be accessed also by normal users. <br>In our 32 bit implementation we only used this image except for the last program, (<a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-05-DistanceTimer">DistanceTimer</a>), in which we needed to enter also another memory area (the one related to the System Timer), so we also used <code>/dev/mem</code>. <br>Instead in the 64 bit implementation we always access <code>/dev/mem</code>. <br>
To be able to use the memory you have first to open the device file and then map the portion of memory that you need. You have to use:
<ul>
<li><a href="http://man7.org/linux/man-pages/man2/open.2.html"><code>int open(const char *pathname, int flags)</code></a><br> which opens the file specified by <code>pathname</code> and returns a file descriptor, a non-negative integer number  that can be use subsequenquently for others system calls. <code>flags</code> specifies the open mode (read/write/read and write/...) in which you want to open the file.</li>
<li><a href="http://man7.org/linux/man-pages/man2/mmap.2.html"> <code>void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset)</code></a><br> which creates a new mapping in the virtual address space of the calling process. This function takes in input 6 parameters:
<ol>
<li><code>address</code> the address at which the mapping has to start (if NULL the kernel decides autonomously where to start it)</li>
<li><code>length</code> the number of bytes in memory that we want to map (it has to be a multilple of a virtual page size)</li>
<li><code>prot</code> the level of protection of the mapping</li>
<li><code>flags</code> specifications for the mapping</li>
<li><code>fd</code> file descriptor returned by open</li>
<li><code>off_t</code> address in memory where to start the mapping</code></li>
</ol></li>
</ul>
This function returns the  virtual memory address of the mapped memory. <br>
At the end of the program is important to unmap the mapped memory and close the device file. To do so we used the functions:
<ul>
<li><a href="http://man7.org/linux/man-pages/man2/mmap.2.html"><code>int munmap(void *addr, size_t length)</code></a><br> in which you specify the virtual memory address where to start unmapping and how many bytes you have previously mapped </li>
<li><a href="http://man7.org/linux/man-pages/man2/close.2.html"><code>int close(int fd)</code></a><br> which closes the file descriptor, so that it no longer refers to the file and may be reused</li>
</ul>

<h3>Pin setting</h3>
<h3>Our programs</h3> 
We created different programs that uses the GPIO:
<ul>
<li><a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-01_BlinkLED">BlinkLED</a>: simple program that configures a pin as output and blinks a LED connected to it.</li>
<li> <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-02_Button">Button</a>: simple program that configures a pin as input and counts how many times a button connected to the pin is pressed.</li>
<li> <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-03_ButtonLED">ButtonLED</a>: it combines the two previous programs, blinking a LED when a button is pressed.</li>
<li> <a  href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-04_Distance">Distance</a>: program that interacts with an ultrasound distance sensor and tells the user if an object has been detected.</li>
<li> <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-05-DistanceTimer">DistanceTimer</a>: program that integrates the previous one, exploiting the functionalities of the System Timer of the GPIO (see Broadcom peripheral <a href="https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/BCM2835-ARM-Peripherals.pdf">specification</a>, page 172) to calculate the distance at which an object is detected.</li>
</ul>



