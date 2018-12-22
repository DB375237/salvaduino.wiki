Information about the coin acceptor can be found [here](https://www.sparkfun.com/products/11636).

Guidance about how to set up the coin acceptor can be found [here](https://github.com/sparkfun/HaterMatic/wiki/Setting-up-the-coin-acceptor).

## Configuration (DIP Switch)

Switch| Function| Value
:---: | :---: | :---:
3 | Interface (serial/parallel)| ON - RS232
4 | Coin Reject | ON - a high level (> +3V) signal on serial pin #5 rejects coins

([datasheet](https://github.com/DB375237/salvaduino/blob/master/datasheets/6CoinAcc.pdf))

## Connections
Arduino Pin| Function | Related code
:---: | :---: | ---
D0|UART - RX| [CoinAcceptor Library - CoinAcceptor.cpp](https://github.com/DB375237/salvaduino/blob/master/libraries/CoinAcceptor_1.0/CoinAcceptor.cpp)
D4 | Coin Reject| [salvaduino.ino](https://github.com/DB375237/salvaduino/blob/master/salvaduino.ino)

(next - [Solenoid Lock & Driver](../wiki/Solenoid-Lock-&-Driver))