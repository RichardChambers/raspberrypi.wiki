A Light Emitting Diode (LED) is a type of diode which means it has a polarity that must be considered.

An LED allows current to flow in only one direction, from the anode to the cathode.

For example if you want to have GPIO #17 to turn on and turn off an LED then you would have a circuit as follows:

* patch wire from GPIO #17 to anode of the LED (the long leg)
* 200 ohm resister from cathode of the LED (the short leg) to GND (ground)

Then the program would drive GPIO #17 HIGH to light the LED and drive it LOW to turn the LED off.

![diagram of LED polarity](https://github.com/RichardChambers/raspberrypi/blob/master/wiki_images/led_diagram.png)
