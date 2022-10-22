We read *.JP3 file from the FLASH, convert it to PCM data, which is then output (using DMA) to the Digital->Analog device (which goes directly into an analog amplifier).

We output sound directly from the ESP32 using DMA and the DtoA driver.
Output is on pins 25 and 26.

STRUCTURE:
Our driver is the SndPlayer class. 
* It reads an MP3 file from flash, and uses the 'minimp3.h' library (note: self contained - no .h file) to convert to PWM.
* As we are reading and converting, we check for the start/stop button.
* 'startPlayerTask' instantiates an 'Output' derived class to output the PWM data thru the selected audio device (see USE_I2S macro in config.h)
