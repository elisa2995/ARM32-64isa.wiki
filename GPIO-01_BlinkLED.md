The aim of this program is to blink 5 times a led connected to pin 17. 
<h3>Setup</h3>
<table>
<tr>
<td width="50%">
The following images show how you have to connect the led to the board. Starting from Vcc (3.3V) you have to connect a resistor (we used 220Ohm resistors) to the anode(+) of the LED, while its cathode is connected to pin 17. <br>A LED is a Diode, so to be turned on a suitable voltage has to be applied to its leads. Since the anode is at 3.3V, we need to connect the cathode to ground if we want to light the LED. 
<br>Notice that at the beginning the voltage of the pin is floating, therefore it may happen that your LED is already on before the program even starts. It's important to initialize the pin to Vcc so that at the beginning the LED is off since the difference of potential at its leads is 0V.
</td>
<td >
<a href="https://raw.githubusercontent.com/elisa2995/ARM32-64isa/master/media/01_BlinkLED.png?token=AY_nOW1C0tEoTdkg6mP7Dl1MxVtHrbI0ks5abvXvwA%3D%3D"><img width="100%" src="https://github.com/elisa2995/ARM32-64isa/blob/master/media/01_BlinkLED.png"  ></a>
</td>
<td width="15%">
<img src="https://github.com/elisa2995/ARM32-64isa/blob/master/media/01_BlinkLEDCircuit.png">
</td>
</tr>
</table>
<br>

<hr>
<h3> How the program works </h3>
The program consists of 4 source files, each of them implementing a different functionality. Has you may already have understood from the <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO">GPIO introduction</a>, in this program we will need to : 

<ol>
<li><a href="#mapping">Map the GPIO memory to a main memory location so that we can access it</a></li>
<li><a href="#configure">Configure the pin function</a></li>
<li>Initialize the voltage of the pin to Vcc, to be sure that our LED is initially off</li>
<li>Switch 5 times between LOW and HIGH voltage, waiting 1 second in each state, to make the LED blink</li>
</ol>

We now analyze how each of these functionalities is implemented:

<h4 id="mapping">1 - Mapping the GPIO memory to a main memory location</h4>

This functionality is implemented in the assembly file blinkLEDxx.s.
As explained in the intro, we first need to open the device file, which in case we're working with Raspbian (32bits) is <code>dev/gpiomem</code>, while in Gentoo (64bits) is <code>dev/mem</code>. 
Calling the open function is straightforward: since it needs 2 parameters, we need to load them in the first two registers (r0,r1 - x0,x1) as established by the Procedure Call standard. Then we just branch and link to the function, which will return in register r0(/x0) the file descriptor.
<table>
<tr>
<th><a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/32bit/GPIO/01_BlinkLED/blinkLED32.s#L53-L64">32bits</a></th>
<th><a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/64bit/GPIO/01_BlinkLED/blinkLED64.s#L52-L61">64bits</a></th>
</tr>
<tr>
<td><code>
<pre>
 ldr     r0, deviceAddr  @ address of /dev/gpiomem
 ldr     r1, openMode    @ flags for accessing device
 bl      open
</pre>
</code></td>
<td>
<code>
<pre>
ldr     x0, deviceAddr  // address of /dev/mem	 
ldr     x1, openMode    // flags for accessing device
bl      open
</pre>
</code>
</td>
</tr>
</table>
The following instructions check that the file was opened correctly (open returns a -1 if an error occurred) and eventually print a message on the screen and exit the program.
<br><br>
Once the file is opened correctly, we can use the file descriptor returned by open to map the memory to a main memory location. As we have already seen in the intro, the <code>mmap</code> function requires 6 arguments, but the calling procedure for AARCH32 reserves only 4 register to pass parameters. This means that the function will look for the last two parameters at the top 2 positions of the stack. Therefore when working with the 32bit OS we will need to push them into the stack and pop them once the function is called, while with 64 bits we can use x0,...,x5 with no problem:
<table>
<tr>
<th><a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/32bit/GPIO/01_BlinkLED/blinkLED32.s#L63-L79">32bits</a></th>
<th><a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/64bit/GPIO/01_BlinkLED/blinkLED64.s#L63-L77">64bits</a></th>
<tr>
<tr>
<td><code><pre>
    mov     r4, r0          @ use r4 for file descriptor
    ldr	    r5, gpio	    @ address of the GPIO
    <b>push    {r4, r5}</b>
    mov     r0, #NO_PREF    @ let kernel pick memory
    mov     r1, #PAGE_SIZE  @ get 1 page of memory
    mov     r2, #PROT_RDWR  @ read/write this memory
    mov     r3, #MAP_SHARED @ share with other processes
    bl      mmap
    <b>pop     {r4, r5}</b>
    cmp     r0, -1          @ check for error
    bne     mmapOK          @ no error, continue
    ldr     r0, memErrAddr  @ error, tell user
    bl      printf
    b       closeDev        @ and close /dev/gpiomem
</pre></code></td>
<td><code><pre>
    mov     x19, x0         // use x19 for file descriptor
    mov     x0, #NO_PREF    // let kernel pick memory
    mov     x1, #PAGE_SIZE  // get 1 page of memory	
    mov     x2, #PROT_RDWR  // read/write this memory
    mov     x3, #MAP_SHARED // share with other processes	
    <b>mov     x4, x19	    // <b>/dev/mem</b> file descriptor</b>
    <b>ldr     x5, gpio        // address of GPIO</b>
    bl      mmap	
    cmp     x0, -1          // check for error
    bne     mmapOK          // no error, continue
    ldr     x0, memErrAddr  // error, tell user
    bl      printf
    b       closeDev        // and close /dev/mem
</pre></code></td>
</tr>
</table>

<h4 id="configure">2 - Configure the pin function</h4>
Now that we can access the GPIO registers, we need to configure the function of the pin, hence we need to modify the GPFSEL registers, which can be found at the beginning of the GPIO memory (see <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO#pinSetting">here</a>).
<br>
The part of the program that is in charge of configuring the pin functions is implemented in the assembly files gpioPinFSelectxx.s (<a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/32bit/GPIO/01_BlinkLED/gpioPinFSelect32.s">32bit</a>, <a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/64bit/GPIO/01_BlinkLED/gpioPinFSelect64.s">64bit</a>). This file basically consist of a single routine, which takes as input the address of the GPIO in mapped memory, the pin number and the desired function, and updates the right register accordingly. This routine will be called outside this file, hence it is made global through the global directive (<code>.global gpioPinFselect</code> (<a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/32bit/GPIO/01_BlinkLED/gpioPinFSelect32.s#L18">32bit</a>,<a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/64bit/GPIO/01_BlinkLED/gpioPinFSelect64.s#L15">64bit</a>)).
<br> The first thing to do here is to find out the address of the register that we want to modify. Each GPFsel register configures up to 10 pins, and reserver 3 bits for each pin (hence bit 30-31 are not used). As reported in the BCM2835 documentation at page 92, the function codes are:
<ul>
<li>000 = input</li>
<li>001 = output</li>
<li>100 = alternate function 0</li>
<li>101 = alternate function 1</li>
<li>110 = alternate function 2</li>
<li>111 = alternate function 3</li>
<li>011 = alternate function 4</li>
<li>010 = alternate function 5</li>
</ul>
For the aim of this program we need to configure pin 17 as an ouput, therefore the third parameter passed to the function is 1 (<a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/32bit/GPIO/01_BlinkLED/blinkLED32.s#L86">32bits</a>, <a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/64bit/GPIO/01_BlinkLED/blinkLED64.s#L87">64bits</a>). 
<br>The first thing to do now, is to find out the address of the register we're going to modify, which will be a base + an offset calculated as follows:
<br><code>offset = (pinNumber/pins_per_regs)*4 (bytes for each register)</code> (which in our case is 17/10 = 1)
<br>Next we have to find out which bits we have to modify, the "internal offset" in the register. To do so we calculate the remainder of the previous division <code>remainder = pinNumber - pinNumber*offset</code> and multiply it by 3, because each pin is configured by 3 bits (in our case remainder = 17-1*10=7). The remainder multiplied by 3 indicates the number of shifts that we have to perform to place the function number in the right position.
The following images will make it all clearer:

Here's the code to perform these operations:
<table>
<tr>
<th>
<a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/32bit/GPIO/01_BlinkLED/gpioPinFSelect32.s#L34-L54">32bits</a>
</th>
<th>
<a href="https://github.com/elisa2995/ARM32-64isa/blob/7b6539b6a37b7b2ddbf0a719d9b15fc2110857a9/64bit/GPIO/01_BlinkLED/gpioPinFSelect64.s#L33-L55">64bits</a>
</th>
</tr>

</table>