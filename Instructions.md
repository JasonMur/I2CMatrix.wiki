**I2CMatrix Instructions**

1. Build the MAX7219 circuit using breadboard.

![MAX7219 cct](https://github.com/JasonMur/I2CMatrix/blob/master/7219cct.png)

2.  Mount the LogiPi onto the Raspberry Pi GPIO.  If using a Raspberry Pi 2 or 3 make sure to insulate the Ethernet connector on the Raspberry Pi as there is a risk that it may short out pins on the LogiPi.
 
![LogiPi on Pi](https://github.com/JasonMur/I2CMatrix/blob/master/LogiPionPi.png)

3.  Connect the LogiPi to the Max7219 cct using PMod 1 pins 3, 4 and 7.

![Max7219 to LogiPi](https://github.com/JasonMur/I2CMatrix/blob/master/7219cct2.png)

4.  Be sure to enable the Raspberry Pi I2C Interface via the raspi-config file:

![](https://github.com/JasonMur/I2CMatrix/blob/master/i2c-menu.png)

5. Load the [I2CMatrix.xise](https://github.com/JasonMur/I2CMatrix/blob/master/I2CMatrix.xise) project into Xilinx ISE 14.7 and generate the I2CMatrix.bit programming file or alternatively just download the precompiled [I2CMatrix.bit](https://github.com/JasonMur/I2CMatrix/blob/master/I2CMatrix.bit) image.

![](https://github.com/JasonMur/I2CMatrix/blob/master/Screenshot%20from%202016-12-26%2013-09-44.png)

6. Upload the image to the LogiPi using the following command:

_logi_loader I2CMatrix.bit_

7. Run the [i2cMatrix.py](https://github.com/JasonMur/I2CMatrix/blob/master/i2cMatrix.py) script and enter your text of choice.  The text will scroll across the 8x8 LED matrix display.

_python i2cMatrix.py_

Images of the project ![](https://github.com/JasonMur/I2CMatrix/blob/master/I2CMatrix_1.jpg)![](https://github.com/JasonMur/I2CMatrix/blob/master/I2CMatrix_2.jpg)