# Connections
## Camera Module
![Pin Connection Diagram](https://cdn.instructables.com/FE4/V64C/IUKF37JH/FE4V64CIUKF37JH.MEDIUM.jpg)

OV7670 <-> Arduino

	3v3 - 3v3
	GND - GND
	SIOC - A5
	SIOC - 10 kOhm - 3v3
	SIOD - A4
	SIOD - 10 kOhm - 3v3
	VSYNC - D3
	HREF - Floating, or GND (Diagram shows D8, but this is unnecessary)
	PCLK - D2
	XCLK - 4.7 kOhm - D11
	XCLK - 4.7 kOhm - GND
	D7 - D7
	D6 - D6
	D5 - D5
	D4 - A4
	D3 - A3
	D2 - A2
	D1 - A1
	D0 - A0
	RESET - 3v3
	PWDN - GND

## Frame Capture Button
Button <-> Arduino

	1 - 10 kOhm - GND
	1 - D9
	2 - 5V

## MicroSD Adaptor (To be added)
Adaptor <-> Arduino

        CS - D10
        SCK - D13
        MOSI - D11
        MISO - D12
        VCC - 5V
        GND - GND