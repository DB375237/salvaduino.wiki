Reliable coin detection is a challanging task, so a dedicated peripheral was sought.
The choice fell on the DG600F ([datasheet](https://github.com/DB375237/salvaduino/blob/master/datasheets/6CoinAcc.pdf)).

Information about the coin acceptor can be found [here](https://www.sparkfun.com/products/11636).

Guidance about how to set up the coin acceptor can be found [here](https://github.com/sparkfun/HaterMatic/wiki/Setting-up-the-coin-acceptor).

## Configuration (DIP Switch)

Switch| Function| Value
:---: | :---: | :---:
3 | Interface (serial/parallel)| ON - RS232
4 | Coin Reject | ON - a high level (> +3V) signal on serial pin #5 rejects coins

To provide users a visual clue that coins are rejected, digital pin 4 is connected also to a 3mm red LED via a 180Ω 1/4W resistor.

## Coin Parameters Setting
Parameter| Value| Coin
:---: | :---: | :---:
C1 | 1| 0.50 EUR
C2 | 2| 1 EUR
C3 | 4| 2 EUR

## Connections
The 
Arduino Pin| Function | Related code
:---: | :---: | ---
D0|USART - RX| [CoinAcceptor Library - CoinAcceptor.cpp](https://github.com/DB375237/salvaduino/blob/master/libraries/CoinAcceptor_1.0/CoinAcceptor.cpp)
D4 | Coin Reject| [salvaduino.ino](https://github.com/DB375237/salvaduino/blob/master/salvaduino.ino)

(next - [Solenoid Lock & Driver](../wiki/Solenoid-Lock-&-Driver))