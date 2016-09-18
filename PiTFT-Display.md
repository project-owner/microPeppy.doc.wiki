[PiTFT Display](https://www.adafruit.com/product/2315) has diagonal size 2.2" and resolution 320x240 pixels. It also has four buttons mounted below LCD but those buttons were not used for this project. The display doesn't have touchscreen functionality.

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/tft.jpg|alt=tft]]
</p>

This display comes together with 40-pin GPIO connector. Instead of that connector I soldered just separate pins as display is using just a small subset from those 40 pins. Here are the 9 pins used by this display:

* 1 - +3.3V
* 2 - +5V
* 19 - MOSI (SPI)
* 20 - GND
* 21 - MISO (SPI)
* 22 - GPIO25
* 23 - SCLK (SPI)
* 24 - CE0 (SPI)
* 26 - CE1 (SPI)

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/tft-conn.jpg|alt=tft-conn]]
</p>

[<<Previous](https://github.com/project-owner/microPeppy.doc/wiki/MORNSUN Isolated Power Module) | [Next>>](https://github.com/project-owner/microPeppy.doc/wiki/DROK Speakers)
