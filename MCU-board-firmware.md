## What it is designed for:
* FW is designed to run on [[MCU board]] which has [STM32F103C8T6  microcontroller](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1031/LN1565/PF164476?sc=internet/mcu/product/164476.jsp#) 

## What can firmware do:
* Communicate trough USB ( Virtual Com Port), availible commands

> *  help

> * eeprom  - perfom write/read from eeprom connected to I2C

> * ls - list all I2C devices

> * check - check component connected to probes

* Resolve type and parameters of component connected to probes
* List devices connected on I2C interface
* Read/write device with 7b address connected by I2C interface
 
## Application is divided to:
* component_tester - library for resolving type of component which is connected to probes
* arduino - Arduino like library for STM32F103
* system - cmsis, stdperiph, and usb-fs device driver
* usb - USB configuration and functions

### component_tester
* based on [AVR-Transistortester](http://www.mikrocontroller.net/articles/AVR-Transistortester), but after rewrite and port to STM32 only very litle remains from original code.

* can measure:

> * unipolar transistors, IGBTs

> * bipolar transistors

> * diodes

> * resistors

> * thyristors, capacitors, inductors are implemented but does not work 

* configuration is stored in component_tester/config.h

* uses arduino for controllig ADCs, GPIOs, delays and Serial for output (which is USBSerial)

## arduino
* It is NOT original [Arduino](https://www.arduino.cc/), interface is similar to Arduino, but it allows you to do more with GPIOs
* I know about Maple and others ports of Arduino for STM32, but none of them covered my needs durning developement. That is why I have written this.
* Uses native dedicated HW like I2C.
* Main difference is that you need to create objects like Serial (f.e. from class [[USBSerial]]) or wire (from I2C_t) and pins are not just numbers and are named like PA0

## usb
* code for working USB HW, main parts are:
* [USB descriptros](http://www.beyondlogic.org/usbnutshell/usb5.shtml) in usb_descr.c 
* USB_Isr and arrays of registed usb intr. callbacks in usb_isr.c
* Virtual Com Port functions in usb_prop.c
* USB power management in usb_power.c
* Based on ST examples which can be found there in [ST examples](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1743/LN1734/PF258157)

## How to get FW in HW
* build

> * standard makefile generated from Eclipse is used (yes there is Eclipse project in repository)

> * [Eclipse](https://eclipse.org/), [CDT plugin](https://eclipse.org/cdt/) and [GNU ARM Eclipse plugin](http://sourceforge.net/projects/gnuarmeclipse/) are recommended

> * everything is tested on Ubuntu 15.10 x64

> * default toolkit for arm is used and can be installed by `sudo apt-get install gcc-arm-none-eabi`

* firmware flashing

> * I am using Segger J-link-ARM JTAG/SWD debug probe there are a scripts in uuld_mcu_board_fw/Debug (download2mcu.sh and download2mcu.jlink)


## Firmware parameters
```   
text	   data	    bss	    dec	    hex	filename
29964	    444	    932	  31340	   7a6c	stm32f10x_usb_flash.elf

date         filename                   size
2015-12-18   stm32f10x_usb_flash.bin    30408

`````