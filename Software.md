There are not so many differences in software installation and configuration between **µPeppy** and **Peppy** players. Almost all steps are the same and they can be found in the corresponding [**Peppy** player wiki pages](https://github.com/project-owner/Peppy.doc/wiki/Software). Only **µPeppy** specific features will be mentioned in this chapter.

The Raspbian OS image used for **µPeppy** is Adafruit specific image which has all required changes for 2.2" PiTFT Display. It can be downloaded from [Adafruit web site](https://learn.adafruit.com/adafruit-2-2-pitft-hat-320-240-primary-display-for-raspberry-pi/easy-install).

Pimoroni DAC driver is the same as HiFiBerry DAC+ driver. The details of installation and configuration of that driver can be found on [Pimoroni's web site](http://learn.pimoroni.com/tutorial/phat/raspberry-pi-phat-dac-install).

As **µPeppy** has different screen resolution and doesn't use Rotary Encoders the following changes should be made in the configuration file (config.txt) after installing [Peppy software](https://github.com/project-owner/Peppy.doc/wiki/Peppy).

```
width = 320
height = 240
use.rotary.encoders = False
```
If you are planning to use wireless [connection](https://github.com/project-owner/microPeppy.doc/wiki/Connections) through USB WiFi dongle then additional configuration settings should be done. The details of those changes could be found in the Internet, for example [here](http://raspberrypi.stackexchange.com/questions/37920/how-do-i-set-up-networking-wifi-static-ip).

[<<Previous](https://github.com/project-owner/microPeppy.doc/wiki/Connections) | [Next>>](https://github.com/project-owner/microPeppy.doc/wiki/Woodware)