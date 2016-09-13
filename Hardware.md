The following image shows all hardware ingredients which were used for **µPeppy**. You can use another appropriate components but this wiki will describe installation and configuration of the particular hardware components shown below.

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/hardware.jpg|alt=Hardware]]
</p>

1. [**Raspberry Pi Zero**](https://github.com/project-owner/microPeppy.doc/wiki/Raspberry Pi Zero). This is the smallest model in the Raspberry Pi family. The SD flash card and 40-pin connector are also shown in the image below the Raspberry Pi Zero.

2. [**Pimoroni pHAT DAC**](https://github.com/project-owner/microPeppy.doc/wiki/Pimoroni pHAT DAC). This module has Raspberry Pi Zero form-factor. It converts I2S audio signal received from Raspberry Pi Zero through GPIO connector into audio line output signal. 40-pin connector shown below the DAC was soldered on DAC to connect to the GPIO connector on Raspberry Pi Zero.

3. [**DROK 3W Amplifier**](https://github.com/project-owner/microPeppy.doc/wiki/DROK 3W Amplifier). This module receives line signal from DAC and outputs amplified signal to the speakers.

4. [**MORNSUN Isolated Power Module**](https://github.com/project-owner/microPeppy.doc/wiki/MORNSUN Isolated Power Module). This chip provides stable 5V voltage from the noisy +5V taken from GPIO. Three chips were connected in parallel to get 3 W power as one chip provides only 1 W power. The outputs are connected together through diodes shown in the image next to the chips.

5. [**PiTFT Display**](https://github.com/project-owner/microPeppy.doc/wiki/PiTFT Display). This LCD screen has size 2.2" and resolution 320x240 pixels.

6. [**DROK Speakers**](https://github.com/project-owner/microPeppy.doc/wiki/DROK Speakers). These speakers are 4 Ohm full-range 5W. The diagonal size is 2 inches.

7. [**Infrared Sensor**](https://github.com/project-owner/microPeppy.doc/wiki/Infrared Sensor). This sensor connected to Raspberry Pi Zero allows to control player using any remote control which you have in your disposal. As power pin of this sensor should be connected to +5V it's recommended to connect in series 1kOhm resistor with output pin of the sensor which goes to GPIO (3.3V). The 1kOhm resistor is shown in the image next to the sensor.

8. [**Speaker Grille**](https://github.com/project-owner/microPeppy.doc/wiki/Speaker Grille). These grilles protect speakers from the damage and provide finished look and feel to the back side of the player.

The same [Mechanical](https://github.com/project-owner/Peppy.doc/wiki/Hardware#mechanical-tools) and [Electrical](https://github.com/project-owner/Peppy.doc/wiki/Hardware#electrical-tools) tools were used for making **µPeppy** hardware as for making **Peppy** hardware.

[<<Previous](https://github.com/project-owner/microPeppy.doc/wiki/Home) | [Next>>](https://github.com/project-owner/microPeppy.doc/wiki/Raspberry Pi Zero)