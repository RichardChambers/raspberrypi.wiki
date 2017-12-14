## Notes on: Servos and controlling them

A servo is a device which contains an electrical motor with gears to rotate a shaft to a particular angular position. A servo shaft position feedback circuitry determines the current angular position of the shaft and circuitry to receive a signal indicating a current desired shaft angular position is used to receive shaft rotation commands.

The electrical motor of a servo is typically a small DC motor that has high RPM but low torque and gears are used to gear down the speed at which the servo shaft is turned by the motor while increasing the torque applied to the motion of rotating the shaft.

Different servos have different ranges of motion. The SG90 servo is a fairly standard component of most hobbyist kits and has a range of 180 degrees.

### Control servo position with PWM signaling

Most servos require a steady 50 Hz input signal with a periodic pulse from low to high for a specified time and back to low. The width of the pulse, the amount of time the signal is high, indicates the rotational position of the shaft which is desired. As long as the pulse is seen 50 times a second with a specified width, the servo will maintain that shaft rotation position. If the width of the pulse changes then the shaft rotation position will be changed to match the position indicated by the new pulse width.

### Resources for further reading

Raspberry Pi StackExchange Control Hardware PWM frequency: https://raspberrypi.stackexchange.com/questions/4906/control-hardware-pwm-frequency

Servomechanism | Theory and Working Principle of Servo Motor: https://www.electrical4u.com/servo-motor-servo-mechanism-theory-and-working-principle/

RASPBERRY PI LESSON 28: CONTROLLING A SERVO ON RASPBERRY PI WITH PYTHON: http://www.toptechboy.com/raspberry-pi/raspberry-pi-lesson-28-controlling-a-servo-on-raspberry-pi-with-python/