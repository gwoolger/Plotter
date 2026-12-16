# Code plan

This project will run off an Arduino UNO with CNC shield (V3). That is unless I can get a ESP32 board, in which case I'd switch over and use FluidNC - which I would advise if you have the budget.

Anyway, so on the Arduino Uno, GRBL is about the best firmware to run, with a the GRBL servo one to be able to raise and lower the pen.

The suitable firmware is config B from [github.com/svenhb/GRBL-Plotter/tree/master/Firmware/hex_files](https://github.com/svenhb/GRBL-Plotter/tree/master/Firmware/hex_files).

But read through the info there, as depending on builds this could change in the future.

Then can simply upload using XLoader.

## To do stuff

Once assembled I will update this repo to have the required values that need to be changed, eg the steps/mm, and the servo/spindle values that need changing. But will need the actual machine to test this against.

## Other info

Gcode will likely be easiest to generate using Inkscape to convert to an SVG.

Then using GRBL Plotter to sent the Gcode to the plotter (parent repo to the firmware)
