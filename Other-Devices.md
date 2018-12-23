The money box monitors requires a few additional devices to work:

* a microswitch to detect presence of coin container;
* a microswitch to detect if door is closed properly;
* a pushbutton to reset amount;
* a passive buzzer to provide acoustic feedback; 

## Connections
Arduino Pin| Function
:---: | :---:
A0|coin container microswitch
A1|amount reset pushbutton
A2|door microswitch
D3|passive buzzer

## Library
NewLiquidCrystal Library for I2C LCD (F. Malpartida)<br />https://bitbucket.org/fmalpartida/new-liquidcrystal/wiki/Home


(next - [Appendix A: State Machine](../wiki/Appendix-A:-State-Machine))