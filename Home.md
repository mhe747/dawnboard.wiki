
### [Public released : 9-April-2018]

***
![Logo](https://github.com/mhe747/dawnboard/blob/master/TwoDawn2.jpg)

* **https://hackaday.io/project/146303-beaglesdr**

### Welcome to the dawnboard wiki!

* Yet another SDR project for open source embedded sytems. But this time is turn of the Beagleboard-x15 "the beast", which has been classified as top performing system in the embedded world. It is no more useful to describe it, with its powerful design, with the best current micro-processor TI-AM5728, which has surpassed public expectations. The BeagleSDR will mainly bring up above Beagleboard-x15, Xilinx XC3S500E Spartan 3E FPGA, ATmega328 8-bit AVR Microcontroller, 
ADC TI-ADS5522 12 bits, DAC Analog Devices AD9764 14 bits TxDAC, and Linear Tech LTC6904 I2C 10kHz-68MHz programmable CMOS clock oscillator

------
## BeagleSDR
In some simple words, it is an add-on board ("cape") that turns your Beagleboard-x15 into wave receiver and transmitter.
![photo_beagleSDR](https://github.com/mhe747/dawnboard/blob/master/photo/BeagleSDR_bottom.png)
![photo_beagleSDR](https://github.com/mhe747/dawnboard/blob/master/photo/BeagleSDR_top.png)

## Description
This board should be connected to Beagleboard-x15 to extend its original functionnalities. It stems from the old Tracker board with proven integrated circuits technology, but still has evolved enough to be a bit different. It turns out an open source project with my personnal hobbist involvment.

## Components
Extension board including ADC/DAC/FPGA/AVR/SDRAM for Beagleboard X15, schematics free online.
It uses only Beagleboard X15 port P17 and measures 77 x 82 mm.

	Xilinx XC3S500E Spartan 3E FPGA up to 250 Mhz.
	Micron M25P40 4Mb SPI Flash configuration memory.
	256Mb Synchronous High-Speed CMOS DRAM MT48LC16M16A2P-7E, 16Mb x 16Bit x 4 Banks.
	ATmega328 8-bit AVR Microcontroller @ 8 Mhz.
	ADC TI-ADS5522 12 bits / 80 Mhz with SMA conn. input.
	DAC Analog Devices AD9764 TxDAC 14 bits / 125 Mhz with SMA conn. output.
	50 MHz crystal oscillator and 125 Mhz crystal oscillator
	Linear Tech LTC6904 I2C 10kHz-68MHz programmable CMOS clock.
	3.3V I2C port for off-board expansion.
	UART port / AVR and UART port / FPGA.
	ISP/ICSP port for AVR Arduino development and debugging.
	Xilinx JTAG port for FPGA development and debugging.
	5 Diagnostic LEDs (2 Leds / AVR. and 3 Leds / FPGA).

Transmission(TX) / Reception(RX) bandwith covering up large spectrum.
Low power ~ 5V @ 0.8A

## Idea
100% Open Source Hardware. Free to copy, to share, to improve.
Would be great as an easy hardware and software for public domain. Nice design, easy for beginners.

## Manufacturing status
This PCB has been assembled in prototype. 

## Where to purchase
You can purchase it just on eBay by typing keyword "beagleboard x15".

## Futur objectives
I want to design an add-on that provides certain features, at as low as possible cost, 
I also wanted to provide a self-contained platform for experimentation in university labs.
![photo_beagleSDR](https://github.com/mhe747/dawnboard/blob/master/photo/IMG_20180125_233234.jpg)
![photo_beagleSDR](https://github.com/mhe747/dawnboard/blob/master/photo/IMG_20180415_215942.jpg)

I'm so sorry to tell you if you own the first revision "2017/12/26", to solder one wire between FPGA (pin 71 and pin 45) pins in order to have usage of the McSPI3 from Beagleboard-X15. You should have both McSPI3 and McSPI4 working in full duplex SDR project. The SPI link should be established here between Beagleboard-X15 and BeagleSDR in order to use with Gnuradio plugin gr-spi.

![fix_beagleSDR](https://github.com/mhe747/dawnboard/blob/master/photo/erratum.png)

------

all yocto ipk packages for beagleboard-x15 based on TI processor sdk from : 
* https://groups.google.com/forum/#!topic/beagleboard-x15/B3D5qa0PNTM 
* http://processors.wiki.ti.com/index.php/Processor_SDK_Building_The_SDK 
* http://arago-project.org/wiki/index.php/Setting_Up_Build_Environment
* http://processors.wiki.ti.com/index.php/Processor_SDK_Linux_Filesystem
* http://processors.wiki.ti.com/index.php/Processor_SDK_Linux_Directory_Structure
* http://processors.wiki.ti.com/index.php/Processor_SDK_Linux_create_SD_card_script
* http://processors.wiki.ti.com/index.php/Processor_SDK_Linux_Example_Applications_User%27s_Guides
* http://processors.wiki.ti.com/index.php/Processor_SDK_RTOS_Directory_Structure
* http://processors.wiki.ti.com/index.php/Processor_SDK_RTOS_Image_Processing_Demo
* http://processors.wiki.ti.com/index.php/Processor_SDK_RTOS_create_SD_card_script
* http://processors.wiki.ti.com/index.php/Processor_SDK_RTOS_FAQ
* http://processors.wiki.ti.com/index.php/Processor_SDK_RTOS_Install_In_Custom_Path
* http://processors.wiki.ti.com/index.php/Linux_Core_U-Boot_User%27s_Guide
* http://www.ti.com/tool/PROCESSOR-SDK-AM57X
------