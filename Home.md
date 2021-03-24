Welcome to the EagleParts wiki!


# Content 

this is the WIKI. To get an idea..

this is where the our idea originated from :

https://www.allaboutcircuits.com/projects/build-an-arduino-controlled-am-fm-sw-radio/

[Radio Chip Datasheet Link](https://www.silabs.com/documents/public/data-sheets/Si4840-44-A10.pdf)



## Basics

### AM - FM

Those are different ways of broadcasting radio signals. Both ways transmit the information in the form of electromagnetic waves.

**AM**: Amplitude Modulation. Works by modulating/varying the **amplitude** of the signal transmitted according to the infomration being sent. The Frequency remains constant.
AM has poorer sound quality compared to FM, but is cheaper and can be transmitted over long distances.

**FM**: Frequency Modulation. The Infomration is encoded by varying the frequency of the wave and the amplitude is kept constant. FM ranges in a higher frequency spectrum than AM: From 88 to 108MHz

<p align="center"> 
<img src="images/AM_FM.gif">
</p>


## Let's build this thing - finally!!

We have divided this into 6 parts at the moment:
* Board with Power Delivery
* Board with ESP32
* Board with Radio IC
* Board with amplifier and I2S
* Board with Encoder
* Mainboard


### Power Board

This is how the schematic looks like:

<p align="center"> 
<img src="images/power_sch.png">
</p>

The Radio is meant to run in both battery and network operation. If a 5 V external voltage source is connected, the whole circuit is powered with it and, at the same time, the battery is being charged. The **red ??** LED 
indicates that the battery is being charged (STAT pin is low) while the **green ??** LED is on as soon as the battery is fully charged (STAT pin is high). 
A pMOS transistor runs current when the external voltage source is NOT connected, only then the battery is used as a voltage source. Using an external step down converter, the 5 V are converted to 3.3V as this is what the circuit needs.
The 3.3V can be connected to the rest of the circuit.

**TOBEDONE HERE:**
A New LED (LED_Green) was put into the schematic. It is to check wether the resistance size is ok.

### Radio IC board.

The Radio Chip is the heart of our radio :D
The IC is a Si4840-44-A10. The Datasheet can be found [here](https://www.silabs.com/documents/public/data-sheets/Si4840-44-A10.pdf) once again.

**Short Summary of Radio IC:**

<p align="center"> 
<img src="images/RadioIC.png">
</p>

The IC makes it possible to receive both AM and FM signals. For this, different antennas are needed: A ferrite loop for AM, and a telescopic/whip antenna for FM.
The AM and FM circuit is mainly for denoising and amplifiying. A potientiometer allows to adjust the receiver frequency. This leads to an interrupt (Pin #2). 

<p align="center"> 
<img src="images/radio_sch.png">
</p>

**I2C communication - RadioIC side**

The ESP32 and the RadioIC communicate over I2C. 
These pins of the RadioIC are used for the I2C communication: SCLK, SDIO, RESET (Pin #15-17). Additionally Pin 2 (IRQ, active high) as an interrupt routine.



The Si radio chip in this project is an I2C slave device having a fixed address of 0x11 (0010001b), with the ESP32 as the master device.
A bus  mode  clock  speed  of  10 kHz*  or higher (up to 50kHz)  is  recommended.
When the device detects the band switch position is changed, it will interrupt the hostsystem controller via the IRQ pin.

This is how the communication is done:

<p align="center"> 
<img src="images/I2C_communication.png">
</p>

More on this: [Programming Guide](https://www.silabs.com/documents/public/application-notes/AN610.pdf)

### Amplifier

This is how the schematic looks like:

<p align="center"> 
<img src="images/amplifier_sch.png">
</p>

The PAM 8403DR is used as an amplifier. Find the datasheet [here](https://www.diodes.com/assets/Datasheets/PAM8403.pdf)

It works like the following:

<p align="center"> 
<img src="images/amplifier_pic.png">
</p>



### Display ST7789V to ESP32 

Pins: 

<p align="center"> 
<img src="images/display_pins.png">
</p>

**Ideas:**
- Lets have a clock as a screen saver
- Lets have a fancy boot screen (But not "mandelbrot!!")

### Encoder 

BOURNS PEC11R-4225F-S0024 Inkrementaler Drehgeber: http://www.farnell.com/datasheets/2360546.pdf


<p align="center"> 
<img src="images/Poti_Encoder.png">
</p>

### Next Steps
- Be able to somehow control display with toggle switch 
- try display with actual ESP32 board
- finalize schematics and order from "ChinaChinaChinaChina" (citated Trump)
- always document all stuff and take photos
- be nice with each other, and with the only remaining display.



### Important Links:

https://github.com/cbm80amiga/Arduino_ST7789_Fast

https://www.waveshare.com/wiki/2inch_LCD_Module

https://github.com/Bodmer/TFT_eSPI


Some random stuff to sort:

"Working  with  an  external  MCU with  LCD/LED  driver,  Si4840/44-A10  can  output  
the AM/FM/SW    frequencies,    band,    Bass/Treble    andstereo/mono  information  to  display  on  LCD/LED,  
while using a simple potentiometer at the front end for analog-tune."

 
#Useful Links

Amplifier
=========

PCM5102APWR I2S http://wiki.friendlyarm.com/wiki/images/d/d3/SCHEMATIC_NanoHat_PCM5102A.pdf

5V Step Up http://www.farnell.com/datasheets/3118422.pdf 



