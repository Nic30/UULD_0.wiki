## What it is designed for:
* FW is designed to run on [[MCU board]] which has [STM32F103C8T6  microcontroller](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1031/LN1565/PF164476?sc=internet/mcu/product/164476.jsp#) 

## What can firmware do:
* Communicate with you trough USB (Virtual Com Port)
* Resolve type and parameters of component connected to probes
* List devices connected on I2C interface
* Read/write device with 7b address connected by I2C interface
 
## Application is divided to:
* arduino - Arduino like library for STM32F103
* component_tester - library for resolving type of component which is connected to probes
* system - cmsis, stdperiph, and usb-fs device driver (which is not used yet)
* usb - USB configuration and functions

### component_tester
* based on [AVR-Transistortester](http://www.mikrocontroller.net/articles/AVR-Transistortester), but only names of some functions and some comments left after rewrite and port on STM32.

* can measure:

> * unipolar transistors, IGBTs

> * bipolar transistors

> * diodes

> * resistors

> * thyristors, capacitors, inductors are implemented but does not work 