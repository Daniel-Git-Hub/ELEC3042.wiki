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
The following will use [this](../blob/master/SPI/SPIExample.c)
This code is almost identical to the code from SPI Briefing


