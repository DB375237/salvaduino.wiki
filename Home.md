The aim of the project is to build a money box controlled by an Arduino board. 

The money box:
* accepts coins of three denominations (0.50, 1 and 2 EUR);
* displays amount and number of coins on a 16 x 2 LCD;
* amount and number of coins are stored in EEPROM to survive power losses;
* stops accepting coins when its coin container is full (when coins are not accepted, a red LED is lit up); 
* recognizes the owner via an RFID key fob (a Master tag is provided to change user's tag - e.g. in case of loss);
* secures the coin container via a solenoid lock;

The money box ('salvadanaio' in italian) has been nicknamed, following an established tradition, 'salvaduino'. 

### Board/Microcontroller
Arduino UNO (Rev. 1) / Atmega328
	
### IDE
Arduino 1.8.7

### Parts used
* Gettoniera Programmabile (6 tipi di monete) (https://www.futurashop.it/gettoniera-programmabile-6-tipi-di-monete-6168-getton1)
* Display LCD 16x2 con interfaccia I²C (https://www.futurashop.it/display-lcd-16x2-con-interfaccia-i%C2%B2c-2846-lcd16x2ai2c)
* Modulo Read-Write per RFID - 13.56MHz (https://www.futurashop.it/modulo-read-write-rfid-8220-VMA405)
* Mini Elettroserratura 12 Vdc (https://www.futurashop.it/ELLOCK-MINI-ELETTROSERRATURA-12V)
* Misuratore distanza ultrasuoni 2-450 cm (https://www.futurashop.it/misuratore-distanza-ultrasuoni-2-450-cm-2846-misdist04)
* Convertitore di livelli logici bidirezionale (https://www.futurashop.it/convertitore-di-livelli-logici-bidirezionale-7300-llconbi)
* Adattatore Strip/Morsetto per Arduino (https://www.futurashop.it/morshield2)
* #1 pushbutton;
* #1 passive piezo buzzer;
* #2 microswitches;
* #1 5mm red LED;
* #1 180Ω 1/4W resistor;
* #1 1K Ω 1/4W resistor;
* #1 1K5 Ω 1/4W resistor;
* #1 3K3 Ω 1/4W resistor;
* #1 BDX53 NPN Darlington Transistor;
* #1 1N4007 diode;
* #1 5V & 12V DC power supply;