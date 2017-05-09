# Arduino Uno
![Arduino Uno](https://cdn.sparkfun.com//assets/parts/6/3/4/3/11021-01c.jpg)
## Description

16 MHz Microcontroller with ATMega328 microprocessor.

## Manufacturer and Part

Arduino AG

Arduino Uno R3, USB connector: ~20 USD

[Official Website](https://www.arduino.cc/)

# MicroSD Adaptor
![MicroSD Adaptor](http://www.elabpeers.com/media/catalog/product/cache/1/image/800x800/9df78eab33525d08d6e5fb8d27136e95/i/m/img_9400.jpg)
## Description
Circuit board for providing synchronous serial communication to and from and provide power to a MicroSD storage device.
## Manufacturer and Part
Manufacturer and part number unavailable.  A part similar to the one used is available at [GearBest.com](http://www.gearbest.com/other-accessories/pp_218078.html?currency=USD&vip=760238&gclid=CjwKEAjwqZ7GBRC1srKSv9TV_iwSJADKTjaDA2gLMeNo7ahry6MWH27X2wK7qTv0qtd5IfVghoR9CxoCYBLw_wcB): 1~2 USD
## Pins
	CS – Chip Select.  Essentially an “access-enable” switch.  One state (usually active-low) means the chip will receive and respond to the signals coming from MOSI.  Otherwise, it ignores all signals at the input pins.  Useful when dealing with multiple chips, this means only a single MOSI, MISO and SCK can be used to communicate with multiple chips, by activating only the CS for the chip you want to interface with at that time.
	SCK – Serial Clock.  An oscillating signal that tells the receiver exactly when to sample the bits coming to the chip through the MOSI connection.
	MOSI – Master Out/Slave In.  Serial communication from the master (the Uno) to the slave (the MicroSD adaptor).  Used to write data to the MicroSD, for example.
	MISO – Master In/Slave Out.  Serial communication from the slave to the master.  Used to send data from the MicroSD to the master, for example.
	VCC/GND – 5V power supply which an onboard regulator lowers to 3.3V, and common ground.

# Camera Module
![OV7670 Camera Module](https://www.aimagin.com/media/catalog/product/cache/1/thumbnail/9df78eab33525d08d6e5fb8d27136e95/o/v/ov7670-05_1.jpg)
## Description
640 x 480 VGA image sensor module, non-FIFO RAM version.
## Manufacturer and Part
Omnivision

OV7670 Non-FIFO: 7~12 USD

[Data sheet](http://www.electronicaestudio.com/docs/sht001.pdf).
## Pins
	3V3 - Power supply.
	GND - Common gound.
	SIOC - SCCB interface clock.  Nearly identical to I2C interface, but proprietary.
	SIOD - SCCB interface data I/O.
	VSYNC - Vertical synchronization for output.  Indicates the entire frame has been transmitted.
	HREF - Horizontal reference for output.  Indicates the the start and end of transmission for a single line of pixels.
	PCLK - Pixel clock output.
	XCLK - System clock input.
	D0-D7 - Data output pins.
	RESET - Clears all registers and resets them to default values when voltage is low.
	PWDN - Powers down the circuit when voltage is high.

# Additional Electronic Components
3 x 10 kOhm resistor

2 x 4.7 kOhm resistor

1 x push button switch

Miscellaneous wires