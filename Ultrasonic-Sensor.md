![HC-SR04](https://github.com/DB375237/salvaduino/blob/master/documents/HC-SR04.png)
The money box monitors available space in the coin container via an [ultrasonic sensor](https://www.futurashop.it/misuratore-distanza-ultrasuoni-2-450-cm-2846-misdist04).
```
Note: the effectiveness of this choice is yet to be proved.
```
![HC-SR04](https://github.com/DB375237/salvaduino/blob/master/documents/HC-SR04-2.png)
(image retrieved from Internet)

## Connections
Arduino Pin| Function
:---: | :---:
D7|ultrasonic sensor (TRIG)
D8 |ultrasonic sensor (ECHO)

## Library
A (very) basic [library](https://github.com/DB375237/salvaduino/blob/master/libraries/UltrasonicSensor_1.0) has been developed to abstract ultrasonic sensor behaviour.

(next [Other Devices](../wiki/Other-Devices))