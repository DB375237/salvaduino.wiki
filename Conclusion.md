The sketch uses about 16KB (50%) of program storage space.
Global variables use about 1KB (50%) of dynamic memory.
This confirms the initial assumption that a simple device like this is well within the capabilities of the Atmega328.

## Room for Improvement
The money box may be improved in different ways.

### Software
* Refactoring: some instructions are duplicated. This code could be extracted in functions to make sketch smaller and more easily understandable/maintenable;
* Interrupts: the RFID reader supports interrupts. Salvaduino, instead, uses polling to detect the presence of an RFID fob. Since pin 2 is available, the RFID reader interrupt pin could be wired to INT.0 (pin 2) and the sketch could be modified to use [interrupts](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/).


### Hardware/Sensors
The coin tray used (a small plastic kitchen storage containers) was chosen solely because it was readily available.

### Features

(next - [Appendix A: Parts Used](../wiki/Appendix-A:-Parts-Used))