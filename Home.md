# Introduction

PIPduino is a 'duino you can easily Put In a Project.

Additional information coming eventually.

## Features

# Pinout

# Digital
D0: used for TXO
D1: used for RXI
D2: Digital Port
D3: Digital Port
D4: Digital Port
D5: Digital Port
D6: Digital Port
D7: Digital Port

# Analog
A0: Analog Port
A1: Analog Port
A2: Analog Port
A3: Analog Port
A4: used for SDA
A5: used for SCL
A6: Analog Port
A7: Analog Port

## SPI/ISP
The SPI port doubles as the In-System Programming port (AVRISP). Use the solder jumper under the board to select whether to connect D9 to SS for SPI use, or to connect RESET to SS for ISP use.

## I2C
The A4 and A5 pins are dedicated to I2C SDA and SCL use, respectively, since so many sensors speak I2C. Pull-up resistors are included. The board has connections for four I2C devices but you can also daisy chain them, too.

## Serial / FTDI
The D0 and D1 pins are broken out to the FTDI/Serial port for RXI and TXO pins, respectively. The FTDI pins can be used for Arduino program downloading, or can be used for serial I/O. Because there's no pull-up they can also be used for GPIO pins D0 and D1.

# Maximum Ratings

# Programming

# Adding Power