# PlayTask class
This is the central 'workhorse' for **SkullDougery**. 
and is derived from the  [DeviceDef](https://github.com/DougF42/SkullDougery/wiki/Device-Driver-Class) class.

It implements the following functionality:
1. Reads *.mp3 file from the SPIFFS (flash) partition.
1. Decodes the .mp3 file, and plays it on the I2S device. #define statements allow the selection of 
the on-board DAC or an I2S stream output at compile time.
1. Listens to the on-board switch to stop/start playback.
1. Implements a [callback](https://github.com/DougF42/SkullDougery/wiki/Device-Driver-Class#callback-member)  so that other systems can deliver the following commands to control the playback:
* * Start play
* * Pause
* * Stop (and Rewind) play
* * Set Audio level _(note: This is a future option, not currently implemented!)_