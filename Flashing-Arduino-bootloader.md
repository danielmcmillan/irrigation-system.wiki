After board manufacture, the ATmega microcontroller must be flashed using SPI.

This can be done using another board already having the Arduino firmware as a programmer.

1. Connect the ICSP header of the two boards together, except for pin 5 (reset) which should go to another digital output pin of the programmer. The default is Arduino Digital 10, which is pin 7 (ASS) on the controller unit board IO header.
1. Connect with UART to the board being used as the programmer, without connecting 5v.
1. In the Arduino IDE, change Board to "Arduino Pro or Pro Mini" and processor to "ATmega328P 3.3V, 8 MHz"
1. Upload the "ArduinoISP" example sketch to the board
1. Change Programmer to "ArduinoISP" and run Burn Bootloader

Example using controller unit board to flash bootloader to a remote unit board:
![IMG-7355](https://user-images.githubusercontent.com/22465798/202834737-05c66639-b635-406f-9b55-f0826e7db216.jpg)
