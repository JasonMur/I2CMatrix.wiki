**Welcome to the I2CMatrix wiki!** 

This is my first project, designed to gain an understanding of the LogiPi FPGA development board for the raspberry Pi.  The LogiPi board 'piggy backs' on the Raspberry Pi, connecting directly to the Pi GPIO header.

![](https://github.com/JasonMur/I2CMatrix/blob/master/LogiPionPi.png)

The project basically writes a stream of characters to an 8x8 LED matrix.  See the video demo [here](https://github.com/JasonMur/I2CMatrix/raw/master/I2CMatrix.webm)

**The project comprises 3 main parts as follows:**

1.  The circuit design for connecting the MAX7219 to the 8x8 LED Matrix and to the output pins of the LogiPi.

![](https://github.com/JasonMur/I2CMatrix/blob/master/7219cct2.png)

2.  The FPGA firmware, written in VHDL which converts the Raspberry Pi I2C Interface to the SPI compatible MAX7219 Interface.  This firmware is compiled to create an image file which can then be uploaded to the LogiPi FPGA creating a hardware instantiation of the I2C to MAX7219 Interface.

![](https://github.com/JasonMur/I2CMatrix/blob/master/Screenshot%20from%202016-12-26%2013-09-44.png)

3.  The Python script that takes user input (text) and streams the ascii characters column by column to the Raspberry Pi I2C bus.

![](https://github.com/JasonMur/I2CMatrix/blob/master/Screenshot%20from%202016-12-26%2014-42-36.png)

The FPGA firmware was created in Xilinx ISE Project Navigator 14.7 which is free to use.  The firmware design receives data from the Raspberry Pi I2C Interface (SDA = GPIO2 & SCL = GPIO3) and converts this to the MAX7219 (8 digit LED display driver) SPI compatible interface (PMOD1 Pin 3 = MDIO,  PMOD1 Pin 4 = MDC & PMOD1 Pin 7 = MDIOLoad).

You can of course, send data direct from the Raspberry Pi to the MAX7219 using the Pi's native SPI interface, but as previously stated this project was designed to help gain an understanding of the LogiPi and run through a design flow using Xilinx ISE.

**Equipment / Environment**

Raspberry Pi 2 with [Raspbian](https://www.raspberrypi.org/downloads/) OS

LogiPi [from Element 14](https://www.element14.com/community/docs/DOC-69210/l/fpga-development-board-for-the-raspberry-pi).  [LogPi Manual](http://valentfx.com/wiki/index.php?title=LOGI_Pi_User_Manual)

FPGA IDE = [Project Navigator v14.7 (Linux 64 bit)](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/design-tools.html)

Python IDE = [Pycharm Community Edition 2016.2](https://www.jetbrains.com/pycharm/specials/pycharm
/pycharm.html?&gclid=CKfZ6O-hktECFY5WDQodUXkMHA&gclsrc=aw.ds.ds&dclid=CKS39O-hktECFY0LDAodcYYOjQ)

Logic Ananlyser = [Arduino Sump Compatible logic analyser](https://github.com/gillham/logic_analyzer)

8x8 LED Matrix [from Adafruit](https://www.adafruit.com/products/455?gclid=CK2ZpsWkktECFZSIswod97YP4Q)

MAX7219 [IC](https://www.adafruit.com/products/453).  [MAX7219 Data Sheet](https://www.maximintegrated.com/en/products/power/display-power-control/MAX7219.html)
