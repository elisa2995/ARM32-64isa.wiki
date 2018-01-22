The aim of this program is to blink 5 times a led connected to pin 17. 
<h3>Setup</h3>
<table>
<tr>
<td width="50%">
The following images show how you have to connect the led to the board. Starting from Vcc (3.3V) you have to connect a resistor (we used 200Ohm resistors) to the anode(+) of the LED, while its cathode is connected to pin 17. <br>A LED is a Diode, so to be turned on a suitable voltage has to be applied to its leads. Since the anode is at 3.3V, we need to connect the cathode to ground if we want to light the LED. 
<br>Notice that at the beginning the voltage of the pin is floating, therefore it may happen that your LED is already on before the program even starts. It's important to initialize the pin to Vcc so that at the beginning the LED is off since the difference of potential at its leads is 0V.
</td>
<td >
<img width="100%" src="https://github.com/elisa2995/ARM32-64isa/blob/master/media/01_BlinkLED.png"  >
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
<ul>
<li>Map the GPIO memory to main memory so that we can access it</li>
<li>Configure the pin function</li>
<li>Initialize the voltage of the pin to Vcc, to be sure that our LED is initially off</li>
<li>Switch 5 times between LOW and HIGH voltage, waiting 1 second in each state, to make the LED blink</li>
</ul>



