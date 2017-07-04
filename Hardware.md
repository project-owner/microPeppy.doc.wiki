## Updated Hardware Version

The hardware components used for the original version of **µPeppy** can be found below in the section **Initial Hardware Version**. The player was created using discrete components for DAC and Amplifier. Some time after this implementation HiFiBerry released new version of their amplifier for Raspberry Pi Zero model. It's called **MiniAmp** and it consists of DAC and Amplifier on the same board. That's why it eliminates the need in multiple discrete components originally used in **µPeppy** Hardware. So **MiniAmp** replaced separate DAC, Amplifier and Voltage Regulator in a new version of the **µPeppy** Hardware:

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/change.jpg|alt=Change]]
</p>

The wires which go to the Infrared Sensor and to the display were wired directly to the GPIO connector on the **MiniAmp** board. Be aware that this is violation of the board warranty. Do it at your own risk. Finally after all these changes the hardware looks like this:

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/change-1.jpg|alt=Change-1]]
</p>

## Initial Hardware Version

The following image shows all hardware ingredients which were originally used for **µPeppy**. You can use another appropriate components but this wiki will describe installation and configuration of the particular hardware components shown below.

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/hardware.jpg|alt=Hardware]]
</p>

1. [**Raspberry Pi Zero**](https://github.com/project-owner/microPeppy.doc/wiki/Raspberry-Pi-Zero). This is the smallest model in the Raspberry Pi family. The SD flash card and 40-pin connector are also shown in the image below the Raspberry Pi Zero.

2. [**Pimoroni pHAT DAC**](https://github.com/project-owner/microPeppy.doc/wiki/Pimoroni-pHAT-DAC). This module has Raspberry Pi Zero form-factor. It converts I2S audio signal received from Raspberry Pi Zero through GPIO connector into audio line output signal. 40-pin connector shown below the DAC was soldered on DAC to connect to the GPIO connector on Raspberry Pi Zero.

3. [**DROK 3W Amplifier**](https://github.com/project-owner/microPeppy.doc/wiki/DROK-3W-Amplifier). This module receives line signal from DAC and outputs amplified signal to the speakers.

4. [**MORNSUN Isolated Power Module**](https://github.com/project-owner/microPeppy.doc/wiki/MORNSUN-Isolated-Power-Module). This chip provides stable 5V voltage from the noisy +5V taken from GPIO. Three chips were connected in parallel to get 3 W power as one chip provides only 1 W power. The outputs are connected together through diodes shown in the image next to the chips.

5. [**PiTFT Display**](https://github.com/project-owner/microPeppy.doc/wiki/PiTFT-Display). This LCD screen has size 2.2" and resolution 320x240 pixels.

6. [**DROK Speakers**](https://github.com/project-owner/microPeppy.doc/wiki/DROK-Speakers). These speakers are 4 Ohm full-range 5W. The diagonal size is 2 inches.

7. [**Infrared Sensor**](https://github.com/project-owner/Peppy.doc/wiki/Infrared-Sensor). This sensor connected to Raspberry Pi Zero allows to control player using any remote control which you have in your disposal. The steps required to connect infrared sensor to **µPeppy** are the same as the steps to connect it to **Peppy** player.

8. [**Speaker Grille**](http://www.ebay.com/itm/321802403284). These grilles protect speakers from the damage and provide finished look and feel to the back side of the player.

The same [Mechanical](https://github.com/project-owner/Peppy.doc/wiki/Hardware#mechanical-tools) and [Electrical](https://github.com/project-owner/Peppy.doc/wiki/Hardware#electrical-tools) tools were used for making **µPeppy** hardware as for making **Peppy** hardware.

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/h.jpg|alt=h]]
</p>

[<<Previous](https://github.com/project-owner/microPeppy.doc/wiki/Home) | [Next>>](https://github.com/project-owner/microPeppy.doc/wiki/Raspberry-Pi-Zero)