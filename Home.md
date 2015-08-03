# Introduction

PIPduino is a 'duino you can easily Put In a Project. [For sale (soon) on Tindie](https://www.tindie.com/products/bot_thoughts/pipduino).

## Features

 * Each digital and analog pin has a corresponding 5V and GND pin.
 * Flexible power: voltage regulator takes 6.1-15V, power from any 5V/GND pin
 * FTDI / Serial port can power the board
 * SPI port doubles as ISP port, user selectable
 * I2C port for interfacing all those sensors 
 * ATmega328P at 16MHz, Arduino Optiboot, looks like an Uno board
 * Optional 3mm indicator LEDs (leave them off to reduce power consumption)

# Pinout
The PIPduino breaks out dedicated digital and analog pins as well as pins for Serial, SPI, and I2C.

## Digital
 * D0: used for TXO
 * D1: used for RXI
 * D2: Digital Port
 * D3: Digital Port
 * D4: Digital Port
 * D5: Digital Port
 * D6: Digital Port
 * D7: Digital Port

## Analog
 * A0: Analog Port
 * A1: Analog Port
 * A2: Analog Port
 * A3: Analog Port
 * A4: used for SDA
 * A5: used for SCL
 * A6: Analog Port
 * A7: Analog Port

## SPI/ISP
The SPI port doubles as the In-System Programming port (AVRISP). Use the SS solder jumper under the board to select SPI:D9 to use the SPI port with D9 as the slave select pin.

## I2C
The A4 and A5 pins are dedicated to I2C SDA and SCL use, respectively, since so many sensors speak I2C. Pull-up resistors are included. The board has connections for four I2C devices but you can also daisy chain them, too.

## Serial / FTDI
The D0 and D1 pins are broken out to the FTDI/Serial port for RXI and TXO pins, respectively. The FTDI pins can be used for Arduino program downloading, or can be used for serial I/O. Because there's no pull-up they can also be used for GPIO pins D0 and D1.

# Electrical Ratings
Regulator will operate from 6.1-15V. The ATmega328P runs on 5V (5.5V absolute max)

# Programming
## FTDI
You can program with a standard FTDI cable or Sparkfun FTDI basic breakout or equivalent.

## ISP
You can also program with ISP. On the bottom of the board, use the SS solder jumper to select ISP:RES for ISP programming.

# Power
Flexibility is the key here. You can power the PIPduino and power your sensors and devices in many ways.

* Use the onboard regulator. Connect the VIN/GND port to a supply of anywhere from Vcc+0.23V to 16V.
* Bypass the regulator and supply 3.3V or 5V directly to any VCC/GND pin pair.
* FTDI can supply voltage through the VCC pin if the board is not powered. A diode allows you to plug in FTDI whether the board is already powered or not. It drops 0.2-0.5V depending on current draw. 

CAUTION: in any case above, your FTDI adapter's output voltage must be LESS THAN the voltage on the VCC pins of the POWER, ANALOG, DIGITAL, and I2C ports.

## Onboard Regulator
The onboard regulator features reverse bias protection and thermal shutdown protection. Because of the DPAK package for the regulator IC and due to robust thermal design of the board, it has been tested to supply a full 500mA continuous without going into thermal shutdown.

In fact, I torture-tested the board, powering it with a 3S LiPo (~12V), dumping out over 520mA (above the rated spec for the regulator) for a good five minutes. The hottest spot I measured was a stable 140°C on the tab. Ambient temperature was 22°C. The regulator never went into thermal shutdown. When tested at approximately 250mA, the hottest temperature I found after several minutes was a stable 93°C.

Note that a lower input voltage won't make so much heat. And drawing less current means less heat. A higher ambient temperature will reduce heat dissipation, so keep that in mind.

CAUTION: when supplying maximum current, the board gets REALLY HOT!!