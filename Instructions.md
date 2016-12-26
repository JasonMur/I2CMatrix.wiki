**I2CMatrix Instructions**

1. Build the MAX7219 circuit using breadboard.
![MAX7219 cct](https://github.com/JasonMur/I2CMatrix/blob/master/7219cct.png)

2. Create the [I2CMatrix.bit](https://github.com/JasonMur/I2CMatrix/blob/master/I2CMatrix.bit) file and upload to the LogiPi using the following command:

_logi_loader I2CMatrix.bit_

3. Run the [i2cMatrix.py](https://github.com/JasonMur/I2CMatrix/blob/master/i2cMatrix.py) script and enter your text of choice.  The text will scroll across the 8x8 LED matrix display.

_python i2cMatrix.py_