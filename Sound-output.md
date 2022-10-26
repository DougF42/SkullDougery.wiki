We read *.JP3 file from the FLASH, convert it to PCM data, which is then output (using the I2S module on the ESP32) to a MAX98357A class D amplifier chip.

Output is I2S stereo at 8 khz bit rate.

STRUCTURE:
Our driver is the SndPlayer class. 
* It reads an MP3 file from flash, and uses the 'minimp3.h' library (note: self contained - no .h file) to convert to PWM.
* The MP3 converter combined with our driver can accept either stereo or mono. If mono, we copy the 1st channel to the 2nd to internally convert to a stereo signal.
* As we are reading and converting, we check for the start/stop button.
* 'startPlayerTask' instantiates an 'Output' derived class to output the PWM data thru the selected audio device (see USE_I2S macro in config.h)

The I2S module is configured to drive the MAX983571:

## MAX983571
The MAX983571 chip is used to amplify the output from Skulldougery to a level that can drive a speaker. It is a one-channel amplifier, although it is configured (in this application) to mix both left and right channels. 

It is mounted on a PC board (similar to Adafruit Product Id 3006) with an 7 pin in-line header for the digital inputs.
These directly connect to corresponding pins on the chip:

The pin-out is as follows (looking at component side of board with pins towards you):
* 1 LRC (connect to ESP32 as the 'word select' pin)
* 2 BCLK (Bit Clock - directly from ESP32)
* 3 DIN  (Digital input - directly from ESP32)
* 4 GAIN (Gain control)  leave unconnected - options are:
* * 15 Db is connect to ground thru 100k resistor
* * 12 Db if connected to ground
* * 9 Db if unconnected.
* * 3 DB if connect to Vdd thru 100K resistor
* 5 SU  The chip docs call this ~SD_MODE. Connect through 'large' resistor (>1Meg) to 5v Vdd. This selects stero input, mix to mono output. NOTE: The chip can be shut down by bringing this pin low!
* 6 Ground
* 7 VIN  (MAX is 6V). We will drive from the 5v supply.

### USAGE and CONFIGURATION of MAX983571 (for Skulldougery)
* VIN and Ground:__  MAX is 6V. withmax output will be 1.6A - drive directly from power supply.
* Digital inputs MAX:  Vdd+.3volts


