Reliable coin detection is a challanging task, so a dedicated peripheral was sought.
The choice fell on the [DG600F](https://www.futurashop.it/gettoniera-programmabile-6-tipi-di-monete-6168-getton1) ([datasheet](https://github.com/DB375237/salvaduino/blob/master/datasheets/6CoinAcc.pdf)).

Information about the coin acceptor can be found [here](https://www.sparkfun.com/products/11636).

Guidance about how to set up the coin acceptor can be found [here](https://github.com/sparkfun/HaterMatic/wiki/Setting-up-the-coin-acceptor).

## Configuration (DIP Switch)

Switch| Function| Value
:---: | :---: | :---:
3 | Interface (serial/parallel)| ON - RS232 (see note)
4 | Coin Reject | ON - a high level (> +3V) signal on serial pin #5 rejects coins

```
Note: the documentation calls 'RS-232' what is actually a 5V TTL UART.
```

To provide users a visual clue that coins are rejected, digital pin 4 is connected also to a 3mm red LED via a 180Ω 1/4W resistor.

## Coin Parameters Setting
Parameter| Value| Coin
:---: | :---: | :---:
C1 | 1| 0.50 EUR
C2 | 2| 1 EUR
C3 | 4| 2 EUR

## Connections
Arduino Pin| Function
:---: | :---:
D0|UART - RX
D4 | Coin Reject

![Connections](https://github.com/DB375237/salvaduino/blob/master/documents/coin-acceptor-wiring.png)

## EEPROM
The overall amount stored in the money box is saved in the EEPROM after each read. Salvaduino uses EEPROM.update() to perform the write, so it does not rewrites the value if it didn't change. The choice was made to reduce EEPROM wearing.

## Library
* A (very) basic [library](https://github.com/DB375237/salvaduino/blob/master/libraries/CoinAcceptor_1.0) has been developed to abstract coin acceptor behaviour.
* [Arduino EEPROM Library](https://www.arduino.cc/en/Reference/EEPROM)

(next - [Solenoid Lock & Driver](../wiki/Solenoid-Lock-&-Driver))