The sketch uses about 16KB (50%) of program storage space.
Global variables use about 1KB (50%) of dynamic memory.
This confirms the initial assumption that a simple device like this is well within the capabilities of the Atmega328.

## Room for Improvement
The money box may be improved in different ways.

### Software
* Refactoring: some instructions are duplicated. This code could be extracted in functions to make sketch smaller and more easily understandable/maintenable;
* Interrupts: the RFID reader supports interrupts. Salvaduino, instead, uses polling to detect the presence of an RFID fob. Since pin 2 is available, the RFID reader interrupt pin could be wired to INT.0 (pin 2) and the sketch could be modified to use [interrupts](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/).


### Hardware/Sensors
The coin tray used (a small plastic kitchen storage container) was chosen solely because it was readily available.
A few issues were identified:
1. Being wider than taller means that the 'level' of coins will grow slowly in the vertical direction. This may render tricky the detection of available space (coins will tend to stay for a 'long' time in threshold height. A better solution could be to use a taller than wider container;
2. The use of an ultrasonic sensor is very likely a poor choice. These devices require a flat surface to operate correctly (this was discovered once installed!). This condition can hardly be obtained by coins randomly dropped in a box. A better solution could be to use optical sensor (especially in conjunction with observation at point 1);
3. (harder) The money box remains idle most of the time wasting power. Power consumption could be reduced using [sleep mode](https://thekurks.net/blog/2018/1/24/guide-to-arduino-sleep-mode).

### Features
Since about 50% of the Arduino UNO power is still unused, creative makers may introduce new features:
* turn off LCD backlight when room is dark;
* require 4-eyes (e.g. master key and user key) to obtain the money (for undependable teenagers);
* multi-tenancy (shared piggybank for brothers/sisters):
* you name it;

(next - [Appendix A: Parts Used](../wiki/Appendix-A:-Parts-Used))