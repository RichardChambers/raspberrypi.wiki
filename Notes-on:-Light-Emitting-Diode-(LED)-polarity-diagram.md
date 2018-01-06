A Light Emitting Diode (LED) is a type of diode which means it has a polarity that must be considered.

An LED allows current to flow in only one direction, from the anode to the cathode.

For example if you want to have GPIO #17 to turn on and turn off an LED then you would have a circuit as follows:

* patch wire from GPIO #17 to anode of the LED (the long leg)
* resister (200 ohm is typical) from cathode of the LED (the short leg) to GND (ground)

Then the program would drive GPIO #17 HIGH to light the LED and drive it LOW to turn the LED off.

See this article: Picking Resistors for LEDs https://www.evilmadscientist.com/2012/resistors-for-leds/

See this somewhat technical article that provides details about various types of LEDs http://www.electronics-tutorials.ws/diode/diode_8.html

![diagram of LED polarity](https://github.com/RichardChambers/raspberrypi/blob/master/wiki_images/led_diagram.png)
