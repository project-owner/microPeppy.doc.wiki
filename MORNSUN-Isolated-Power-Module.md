Raspberry Pi power line (+5V) is very noisy. The noise is very audible in speakers if amplifier is directly powered from that power line. To get rid of that noise [Mornsun B0505S chip](http://www.mornsun-power.com/uploads/pdf/B_S(D)-W2.pdf) was leveraged. It is isolated +5V voltage regulator. 

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/ms.jpg|alt=ms]]
</p>

1. GND in
2. +5V in
3. GND out
4. +5V out

This is the only suitable chip which I found considering voltage, form-factor and efficiency. It provides only 1W power. That's why for 3W amplifier 3 chips were connected in parallel with outputs separated by diodes.

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/ps.png|alt=ps]]
</p>

The maximum power which you can get from such power regulator (3W) is still less than required for stereo amplifier 3W+3W=6W but I found that it's enough for my needs. If you need more power you can either add more chips or find another chip/regulator which will provide required power.

The chip's efficiency is about 80%. It doesn't need heat sink for normal usage when volume level is in the middle range. Though the enclosure where you place it should have some sort of ventilation.

<p align="center">
[[https://github.com/project-owner/microPeppy.doc/blob/master/images/hardware/psm.jpg|alt=psm]]
</p>

[<<Previous](https://github.com/project-owner/microPeppy.doc/wiki/DROK 3W Amplifier) | [Next>>](https://github.com/project-owner/microPeppy.doc/wiki/PiTFT Display)