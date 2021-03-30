# SPI, Serial Peripheral Interface

SPI is a *de facto standard\** that allows *full duplex\*\** *synchronous\*\*\** comminucation between two (or more) devices.

*\*de facto standard*
*Meaning that while it is commonly accepted and used it is not offically established. This means that while most devices will behave sensibly, becuse there is no regulatory body it is not guaranteed*

*\*\*full duplex*
*Full duplex means that theoretically the standard supports both transmistting a message AND reading a message at the same time, as it will use a different wire for each*
*IMPORTANT due to hardware limitations the ATMEGA328p chip does NOT support full duplex, as it uses the same register for both reading and writing (SPDR register, page 178) this means you are restricted to either reading OR writing*

*\*\*\*Synchronous*
*This means that the the rate of commincation between the two devices is syncronised by a single clock, this is done by using a clock wire*
*This means that the two devices could have wildly different native frequencies but still be able to commicate assuming they can listen to the clock wire*
*A counter example is USART (Serial over Tx and Rx) which realises on the two devices independently comminicating at the correct buad rate*

## Overview

### Setup
The following will use [this](../blob/master/SPI/SPIExample.c)
This code is almost identical to the code from SPI Briefing

Connected using [this](SPIImg/SPISchematic.pdf) schematic.

For the graphs I am using a [8 channel logic anaylser](https://www.aliexpress.com/item/32864412710.html) connected using a program called [Pulse View](https://sigrok.org/wiki/PulseView)
This allows me to see the state of a pin at extreemly small intervals (importantly the logic anaylser is running faster then the Arduino, 24MHz vs 16MHz, meaning it can capture if a wire is pulled high or low with perfect precision.
The program I'm using can also decode the signal

*I don't necessary recommend either over any other alternative, but it is what I own and what I know how to use*

*Also note that a logic anaylzer is not required and in fact I only used it to write this document to show how the comminication works. Typically becuase SPI (and USART and I2C) are well behaved you don't need one (I use mine for debugging hardware)

### Terminolgy

**Rising Edge**
This is when a digital signal changes from a LOW signal to a HIGH signal

**Falling Edge**
This is when the digital signal changes from a HIGH signal to a LOW signal 

![Rising/Falling Image](SPIImg/RisingFalling.png)

**SPI Bus**
The collection of the 4 wires

**Host**
Any device connected to the SPI Bus. These could be sensors, the Arduino, a port expander.

**Master**
A singluar host which everything commicates to (by default slave to slave commincation isn't possible). This host also generates the clock signal.
For most of our applications we will use the Arduino as the master host.
*Some use cases for using the Arduino (ATMEGA328p) as a slave is if we had mulitple programmable chips (for example a Raspberry Pi, another Arduino, etc) we would only declare one host as a master*

**Slave**
All other host on the SPI Bus. These communicate at a rate set by the Master.

**Adress**
This is a normally 7 bits long. Each devices has its own address (sometimes configurable) 
NOT ALL DEVICES USE OR CARE ABOUT ADDRESSES
The MCP23s17 (Port expander) can use addressing


### Wires

**MOSI (sometimes called SDI)**
Master Out, Slave In. *For devices which are purely Slaves (think sensors) this pin can be called SDI, Slave Date In*
This is the wire that the Master changes and the Slaves read from


**MISO (sometimes called SDO)**
Master In, Slave Out. *For devices which are purely Slaves (think sensors) this pin can be called SDO, Slave Date Out*
This is the wire that the Slaves changes and the Master read from


**SCK**
Master Clock Output
The Master sends a square wave out on this wire, and all hosts commicate using the timing set by this wire.
By default, most SPI hosts will communication at CPOL (Clock Polairty) = 0, that is for each bit of commincation it will lead with a rising edge on SCK and a trailing edge will be a falling edge on SCK.
This practically means that it will do a bit of communication on when SCK is high
*this is reversed on CPOL = 1, where it will send/recieve a bit on a low single of SCK*

Further more the way SPI works it has another Mode called CPHA, Clock Phase
For CPHA = 0 (The default)
It will the Master will change MOSI and the Slave will change MISO on the falling edge
And Master will read MISO and the Slave will read MOSI on the rising edge
*For CPHA = 1 this changes so MISO and MOSI get Changed on the rising edge and get read from on a falling edge*

*Some devices do not allow configuration so to understand which modes to set the ATMEGA328p chip to read that devices datasheet, often this information can be found in the "timing" chapter of those datasheet. AS ALWAYS READ THE DATASHEET*

**CS (or sometimes called SS)**
Chip Select (or Slave Select)
There are two options for creating an SPI Bus either with a single CS wire for all hosts or an individual CS wire between each Slave and the Master.
In the former case you will need to use addressing this can lead to complexity BUT it will only ever use 4 wires
The later case can be faster (as you don't need to send an address message) BUT it will can use more then just 4 wires.
The standard recommends and assumes that you are using the later. With each device having its own chip select wire.
Most hosts will recognise a message commication when this wire is pulled low.
Ignoring the SPI Bus when it is pulled high.
*This means to start a conversation you need to clear the bit in your PORT (PORTB and PORTD) to c

Again not all hosts support using Addressing with a shared CC or they might require addressing.
READ THE DATASHEET for that device to find out what it supports as well as how to change that mode