3 Watt power per speaker is enough for small boombox. [DROK 3W Amplifier](https://www.amazon.com/DROK-Digital-Amplifier-Dual-Channel-Support/dp/B00C4M6TGG) is class D amplifier in pretty small package. It comes with all necessary connectors and wires. With +5V power supply it provides 3W stereo signal on 4 Ohm speakers. The amplifier can be powered directly from +5V GPIO pin on Raspberry Pi Zero. But that power line is very noisy. You can barely hear anything behind that noise. Therefore some [isolated power module](https://github.com/project-owner/microPeppy.doc/wiki/MORNSUN-Isolated-Power-Module) was used to kill the noise.

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/amp.jpg|alt=amp]]
</p>

Unfortunately the model which I got didn't have any mounting holes. Therefore the input signal connector of the amplifier was glued by super glue to the small PCB which in turn was mounted on top of the DAC:

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/amp-conn.jpg|alt=amp-conn]]
</p>


[<<Previous](https://github.com/project-owner/microPeppy.doc/wiki/Pimoroni-pHAT-DAC) | [Next>>](https://github.com/project-owner/microPeppy.doc/wiki/MORNSUN-Isolated-Power-Module)
