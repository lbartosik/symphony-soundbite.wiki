
***
Welcome to the symphony-soundbite wiki!

Symphony Soundbite development board with modifications for software UART
![](https://i.ibb.co/Wxy6KJd/IMG-20190301-154943.jpg)



Steps to run serial communication with the Soundbite board:
* Clone workspace 
**git clone https://github.com/lbartosik/symphony-soundbite.git**

* Start Symphony Studio IDE and set its workspace to the cloned one.

* Clean and compile **dsp_crt0** and **Main** projects.

* Run **OpenOCD** (Open On-Chip Debugger) and start debugging of **Main** (debugger will stop at function **main**).

![](https://i.ibb.co/w7qRp0f/studio.jpg)

* Setup UART configuration to baud rate 9600, 8 data bits, 1 stop bit, parity off, flow control off
and let the debugger run by pressing **Resume**. And voila wheel invented once again.

![](https://i.ibb.co/bRHbDT2/console.jpg)
