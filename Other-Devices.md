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

![Other Devices](https://github.com/DB375237/salvaduino/blob/master/documents/salvaduino-other-peripherals.png)

## Library
Two (very) basic libraries have been developed to abstract buttons/switchs and buzzer behaviours.<br />
* [Button_1.0](https://github.com/DB375237/salvaduino/blob/master/libraries/Button_1.0)<br />
* [Beeper_1.0](https://github.com/DB375237/salvaduino/blob/master/libraries/Beeper_1.0)

```
Note: the button library implements debouncing logic.
```

(next - [Appendix A: Parts Used](../wiki/Appendix-A:-Parts-Used))