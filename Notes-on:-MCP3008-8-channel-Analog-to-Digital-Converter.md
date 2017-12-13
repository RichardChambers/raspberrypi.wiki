## Notes on: MCP3008 8 channel Analog to Digital Converter

The MCP3008 ADC (Analog to Digital Converter) is an Integrated Circuit which measures the voltage level of a signal, an analog signal, and provides a digital numeric value between 0 and 1023 that provides a digital representation of the analog signal.

The MCP3008 talks to the Raspberry Pi over the SPI (Serial Peripherial Interface) which requires certain pins on the the Raspberry Pi to be connected to certain pins on the MCP3008.

The way that the MCP3008 converts the analog signal to a digital signal is by measuring the voltage of the analog signal being sampled and comparing the voltage level to a reference voltage. The basic mathematics is something along the lines of SV / RV * 1023 = DV where SV is the Signal Voltage, RV is the Reference Voltage and DV is the Digital Value.

The Reference Voltage must be the maximum voltage that the Signal Voltage may attain.

The Raspberry Pi 3 offers two SPI channels.

## Pin out and pin connection diagram

![diagram of MCP3008 and Raspberry Pi connection diagram](https://github.com/RichardChambers/raspberrypi/blob/master/wiki_images/MCP3008_Diagram.png)

## Further reading

For background on the SPI hardware see the following:

Wikipedia topic Serial Peripheral Interface Bus https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus

Sparkfun article Serial Peripheral Interface https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi

