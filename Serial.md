# Printing to Serial, "hello world" and more

WARNING never constantly print to serial with NO delay between messages as this can potentially brick the Arduino (or at least be very painful to upload new code to). As it will no longer be possible to write to serial (and to the code sector) as the buffer (same bufer is used for input and output) will always be full. Of course I'm not your boss so go straight ahead 
For example DO NOT have use this code
```c
while(1){
  serial_transmit('A');
}
```


Here is the code in full: https://github.com/Daniel-Git-Hub/ELEC3042/blob/main/Serial/SerialExample.c 

*note in the provided full code I used the delay function from `#include <util/delay.h>` but remeber that we are NOT allowed to use any libaries so don't submit that delay*



## Init
```c
void serial_init(unsigned long baudrate){
    UBRR0 = ((16000000UL / (baudrate * 8UL))-1); //Set our Baud Rate Register using our prescalar formula
        
    UCSR0A |= 0b00100000; //Enable double speed mode, as discussed this is by default 1 anyway and what most serial readers expect
    
    USCR0C  = 0b00000110; //Set it to transfer 8 bits per message (this is the default anyway). Note the third bit for dictating UCSZ0 is located in the UCSR0B register
    
    UCSR0B  = 0b00011000; //Enable the reiver and the transmitter
}
``` 

## Transmit
```c
void serial_transmit(uint8_t DataByte)
{
	while (( UCSR0A & (1<<UDRE0)) == 0) {}; // Do nothing until UDR is ready
	UDR0 = DataByte; //Set the transmit
}
```

## Main
```c
int main()
{
  serial_init(115200); //initalise using our desired baud rate
  char str[] = "ELEC3042"; //the data we want to send, (note that this is an array that is 9 characters long as it also has a hidden null character at the end)

	while (1)
	{
    for(int i = 0; i < sizeof(str)/sizeof(str[0]); i++){ //for each character
      serial_transmit(str[i]); //transmit
    }
		delay_ms(2000); //a delay function defined elsewhere that waits a certain number of milliseconds
	}
	return 0;
}
```



## How to see output

Assuming that we have a program that works and sends a message to serial how do we view this message? I use a combination of 3 programs Arduino, PuTTY and Python

IMPORTANT To upload code you will need to stop/close an active serial reader as only one application can access a port at once.


### 1) Arduino IDE, the simplest, tested in Windows and Linux

As you already probably (and hopefully) have this program installed this is the simplest and easiest to use.
1. Open Arduino IDE
2. Select the port your arduino is connected to (from tools -> port)
3. Open the serial monitor (top right OR tools -> serial monitior OR Ctrl+Shift+M)
4. In the lower left of the serial monitor select our baud rate
5. When you need to upload more code you only need to close the serial monitior and not the IDE

Pros: Simple to use, already installed software for AVR programming, has a Serial write feature, easy to turn off
Cons: Slow

### 2) PuTTY, easily configurable, tested in Windows

[PuTTY](https://www.putty.org/) is a free program for windows and unix that facilitate various communication protocols (mainly SSH, Telnew, Rlogin (these three are irrelevant for us) and Serial)

1. Open PuTTY
2. In Session tab click "Serial" 
3. In Session tab enter Serial line (ie "COM7") and Speed (buad rate, ie 9600)
4. In Serial tab select modes (the defaults are the same as the ATMEGAs defaults)
5. Optionally In Session tab enter a name in "Save Sessions (ie COM7EIGHTBITS) and click save
  In the future you only need to double click on that name to load these settings again


Pros: Easily customisable, simple enough, allows the saving of different profiles (for example one profile at 9600 baudrate and 9 data bits and another profile for 115200 baudrate and 8 data bits)
Cons: takes the most time to start up, doesn't display non printable characters, is another program that you will need to install

### 3) Python, the one I prefer, tested in Windows and Linux

The problem with both Arduino serial and PuTTY is that they automatically convert everything to ASCII character, this is okay with we are sending letters and symbols but what if we want to send numbers, at the moment we would have to take the numbert then translate it into base10 then for each digit convert it to a character then send that character.

*For example 0x01100110 -> 102 -> '1' + '0' + '2', this will take 3 bytes to send*

While doable this is both slow and tedious, when often, in AVR programming, we want to see the bit representation of a register anyway (for example when debugging sending the current readings of PINB to serial, or sending the ADC results for easy viewing).

So I created a simple python program that reads a byte from serial (1 message) then prints out, the reading number (how many bytes has it read so far), the character representation of the sent byte, the hex representation of the byte, and the binary represenation of the byte

*for example when I transmit the character 'E' and it is my 104th message my code would show an output of `104 : E : 69 : 0x45 : 0b1000101`*

For this you will need both [python](https://www.python.org/) and a libary called [pySerial](https://pyserial.readthedocs.io/en/latest/pyserial.html) (installation guides in both)

And my code: https://github.com/Daniel-Git-Hub/ELEC3042/blob/main/Serial/serial_read.py 

then to run it go in cmd/terminal from the directory with the serial_read.py file go "python serial_read.py"

to stop the program press ctrl+c (may take a few presses)

*my code does 3 things, first it interfaces with the correct serial port using a desired configuration, then it reads the next incoming byte, then it prints it while converting it into different forms*

Pros: lightning fast to run once you know the commands, displays more useful information, highly customisable
Cons: Requires multiple software packages, requires a basic understanding of how to open a .py to configure, 


*note if you want it to serial write, code it yourself (or copy and paste of stackoverflow)*


## Further reading, how I use it

As I often want to use Serial printing in most of my projects I instead placed `serial_init()` and `serial_transmit()` into a header. This always me to include that file and call these functions easily from any project and when it comes time to submit all I need to do is delete any line with serial in it.s

