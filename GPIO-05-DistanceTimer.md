This program integrates the program Distance, exploiting the functionalities of the System Timer. In fact,  counting the time between the moment in which the ultrasonic wave is sent and when the echo is received back, it's possible to calculate at which distance the detected object is.

<h3>Setup</h3>
The setup is the same discussed in <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-04_Distance">Distance</a>:
<table>
<tr>
<td width="50%">The following images show how you have to connect the sensor and the board to let the program work. The sensor we used is the Ultrasonic Ranging Module HC-SR04, you can find <a href="https://github.com/elisa2995/ARM32-64isa/blob/master/media/Sensor_HCSR04.pdf">here</a> some documentation.<br>
The sensor has 4 legs. Starting from left to right you have to connect them to GND, pin 11 (ECHO), pin 26(TRIGGER), Vcc respectively.<br>
The sensor works as follow: when the TRIGGER pin is kept HIGH for at leat 10 us the sensor pull up the ECHO pin and starts sending ultrasonic waves. When it receives back the first echo it pull down the ECHO pin .
</td>
<td><a href="https://github.com/elisa2995/ARM32-64isa/blob/master/media/04_Distance.png"><img src="https://github.com/elisa2995/ARM32-64isa/blob/master/media/04_Distance.png"></a></td>
<td width="15%"><a href="https://github.com/elisa2995/ARM32-64isa/blob/master/media/04_DistanceCircuit.png"><img src="https://github.com/elisa2995/ARM32-64isa/blob/master/media/04_DistanceCircuit.png"></td>
</tr>
</table>

<h3>How the program works</h3>
The program follows the steps of the program <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-04_Distance">Distance</a> but it also initializes an area of virtual memory in which the System Timer is mapped. In this way the System Timer registers can be accessed by the program. <br>
To be able to map this area of physical memory we have to access <code>/dev/mem</code> both in AArch32 and in AArch64 so to let this program work <b>it is mandatory<b> to run it as <code>root</code>.
The process of virtual mapping is the same discussed at <a href="https://github.com/elisa2995/ARM32-64isa/wiki/GPIO-01_BlinkLED#mapping">BlinkLED - Mapping the GPIO memory to a main memory location</a>. Since we had to do the mapping twice (once for the GPIO memory and once for the System Timer memory) we created source files in both architectures <code><a href="https://github.com/elisa2995/ARM32-64isa/blob/master/32bit/GPIO/05_Timer/map32.s">map32.s</a></code><code><a href="https://github.com/elisa2995/ARM32-64isa/blob/master/64bit/GPIO/05_Timer/map64.s">map64.s</a></code> which
implement the whole mapping logic.
