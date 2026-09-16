## Background

zBitx transceivers come from the factory with calibrated PA Amplifier values which are stored in a file on the system and read by the zBitx application when it is running. These values may need fine tuning if the file becomes corrupt or deleted.

Similar to the sBitx models, the settings are stored in calibration data file named **hw_settings.ini** located in the _**home/pi/sbitx/data**_ folder. Each band in the file contains values for the frequency range and a scale factor, which sets the mixer input amplification gain level to the RF amplifier chain. In other words, the scale value determines the amount of gain that the amplifier will output from the audio channel.

Here is an example of the 80M band configuration in the file.
```console
[tx_band]
f_start=3500000
f_stop=4000000
scale=0.0042
```


***
### This procedure outlines the calibration process of the V3 model and converted models. While not a precise method, it will provide a good starting point. Achieving exact alignment requires additional diagnostic equipment and voltage/current measurements at specific points on the mainboard and using the two-tone method which is beyond the scope of this procedure.


### What's Required?
* zBitx transceiver
* 50 Ohm Dummy Load capable of handling at least 10 watts
* External wattmeter
* External keyboard/mouse
* zBitx HW Calibrator app available in the zBitx Toolbox


## Procedure
Tip: Rename your hw_settings.ini file if you want to save your old settings.

1. Connect the wattmeter and dummy load to the zBitx via the BNC jack in the following order: zBitx → wattmeter → dummy load.
2. Power on the zBitx transceiver.
3. Launch the zBitx HW Calibrator from the zBitx Toolbox.
4. If the radio isn't currently operating, Press "Start zBitx" from zBitx HW Calibrator and set the Frequency: 3535, Mode: USB, Drive: 100, AGC: OFF, TNDUR: 3, TNPWR: 100, then press the TUNE button.
5. Observe the power output on the wattmeter. If you missed the reading, activate the TUNE button again.
6. In the zBitx HW Calibrator, adjust the Scale field incrementally, either increasing or decreasing the value. After each adjustment, press "Save".
7. Press "Close zBitx" and "Start zBitx" from V3 Powercal Editor, then test the output with the TUNE button again.
8. Repeat steps 4 through 7 for each frequency listed in the chart below, and remember to press **SAVE** in the zBitx HW Calibrator after each adjustment.

Note: Make small adjustments in zBitx HW Calibrator and repeat steps 4 and 7 until you achieve the desired output.
      Typically, increasing the scale factor raises the output power unless oversaturation occurs.
      The best approach is to gradually increase the scale factor until you reach the target power shown in the chart below.
      If you raise the scale factor too much, you risk overdriving the output, which can reduce MOSFET lifespan and cause spurious emissions.
      Decrease the scale factor until you notice a 1-watt drop in power, then make very small adjustments increasing the scale value, such as 0.0045 or 
      0.0046, to fine-tune output power.


This chart shows typical output power per band on a v2 transceiver.

| FREQUENCY | WATTS |
|----------|----------|
| 3535     | 4.9  |
| 5330.5   | 4.1  |
| 7035     | 5    |
| 10135    | 4    |
| 14035    | 5    |
| 18068    | 4.2  |
| 21035    | 2.9  |
| 24895    | 3.8  |
| 28035    | 3.5  |













