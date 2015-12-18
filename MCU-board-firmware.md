## What it is designed for:
* FW is designed to run on [[MCU board]] which has [STM32F103C8T6  microcontroller](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1031/LN1565/PF164476?sc=internet/mcu/product/164476.jsp#) 

## What can firmware do:
* Communicate with you trough USB (Virtual Com Port)
* Resolve type and parameters of component connected to probes
* List devices connected on I2C interface
* Read/write device with 7b address connected by I2C interface
 
## Application is divided to:
* component_tester - library for resolving type of component which is connected to probes
* arduino - Arduino like library for STM32F103
* system - cmsis, stdperiph, and usb-fs device driver (which is not used yet)
* usb - USB configuration and functions

### component_tester
* based on [AVR-Transistortester](http://www.mikrocontroller.net/articles/AVR-Transistortester), but very few have left from original code left after rewrite and port on STM32.

* can measure:

> * unipolar transistors, IGBTs

> * bipolar transistors

> * diodes

> * resistors

> * thyristors, capacitors, inductors are implemented but does not work 

* configuration is stored in component_tester/config.h

* uses arduino for controlig ADCs, GPIOs, delays and Serial for output (which is USBSerial)

## arduino
* it is NOT original [Arduino](https://www.arduino.cc/), interface is similar to Arduino, but it allows you to do more with GPIOs
* I know about Maple and others ports of Arduino for STM32, but none of them covered me needs in that time, I have written this.   
* uses native dedicated HW like I2C.
* main difference is that you need to create objects like Serial (f.e. from class [[USBSerial]]) or wire (from I2C_t) and pins are not just numbers and are named like PA0

## usb
* code for working USB HW, main parts are:
* [USB descriptros](http://www.beyondlogic.org/usbnutshell/usb5.shtml) in usb_descr.c 
* USB_Isr and arrays of registed usb intr. callbacks in usb_isr.c
* Virtual Com Port functions in usb_prop.c
* USB power management in usb_power.c 


## firmware parameters
```   
text	   data	    bss	    dec	    hex	filename
29964	    444	    932	  31340	   7a6c	stm32f10x_usb_flash.elf

date         filename                   size
2015-12-13   stm32f10x_usb_flash.bin    30408

`````
