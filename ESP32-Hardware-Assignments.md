# ESP32 Hardware Assignments
The ESP32 has a multitude of outputs - some with multiple purposes, some dedicated. The following pins have been chosen:

### **Audio Output**
* * Analog output on pin 25 (primary). Stereo may work(not tested) - output on pin 26.
* * There are untested compile-time flags that would allow us to link to an external I2S amplifier. This is not tested, and the default pin assignments may conflict with some of our other operations...

### **NOD (Stepper motor)**
* * GPIO pins 23, 26, 21, 19

### **ROTATE - (Stepper motor)**
* * GPIO pins 18, 17,16,4

### **Eyes (PWM - LED)**
* * GPIO pins 14 (left), 27 (right)
* * Frequency: 1khz(TBD). Resolution: 13 bits.

### **Jaw (PWM - Servo)**
* * GPIO pin 13
* * Frequency: 50hz. Resolution: 13 bits.

