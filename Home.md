# ARM32-64isa
## Comparison between ARM 32 bit and ARM 64 bit instruction sets and performances on a Raspberry Pi 3 model B.

To compare the two different instruction sets and performances we decided to implement different programs:
* secure hash algorithm (SHA) in its two variants SHA256(32 bit) and SHA512(64 bit) 
* programs that use the GPIO

### Setup
First of all, it is necessary to install two different operating systems on the Raspberry Pi, one working at 32 bits and one at 64 bits. It's recomended to use two different SD cards.

We decided to install Raspbian as our 32 bit OS, you can find it on the official website of [Raspberry Pi](https://www.raspberrypi.org/downloads/).

For the 64 bit OS we decided to install Gentoo, which has a full documented wiki at its [github](https://github.com/sakaki-/gentoo-on-rpi3-64bit) repository.

When the boot is completed, you should verify to have on your OS a working version of the GNU Project Debugger ([GDB](https://www.gnu.org/software/gdb/)) for debugging purposes.

To work with the Raspberry Pi you could attach it to a monitor, a mouse and a keyboard, but we decided to use it remotly from our laptops. We linked it with ethernet cable to a modem and we accessed it exploiting the network protocol SSH.
If you use Linux you can use this protocol directly from command line (ssh username@remoteIP), while if you are on Windows you can download [PuTTY](https://www.putty.org/), an SSH and telnet client. Default username and pasword can be found in the documentation of the OS running on the board (Rasbian: username=pi pwd=raspberry; Gentoo: username=demouser pwd=raspberrypi64).
Moreover, you have to verify that ssh is enabled on your Raspberry Pi (for example it's disabled by default on Rasbian). You also have to find the IP address of the device and to do so we used an android app, [fing](https://play.google.com/store/apps/details?id=com.overlook.android.fing). 

Since we decided to work remotly we exploited the SSH file transfer protocol to transfer files from our laptops to the board, using a sftp client ([FileZilla](https://filezilla-project.org/download.php)).
