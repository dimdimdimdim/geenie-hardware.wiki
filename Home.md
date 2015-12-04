# Geenie Hardware Wiki

This wiki describes the hardware design of the Geenie Open Source RPL calculator. Currently, there is only one version: the Geenie128, based on the STM32L476RG microcontroller.

It is has been designed with the following constraints is mind (in this order of importance):
* Easily fabricable by the DIYers (easy to source components, manually solderable)
* Low power consumption (runs on two AAA batteries only)
* Robust (includes all required circuit protections)
* Cheap (uses few parts that are cheaply available)
* Small and nice looking
* Responsive and powerful enough

The features are described below:

### CPU
* ARM Cortex-M4 STM32L476RG microcontroller
* 80MHz operating frequency
* Ultra low power

### Screen
* 2.7 inch Sharp LS027B7DH01 memory LCD
* Monochrome, 400x240 dots
* Ultra low power

### Memory
* 128kB RAM (on STM32 CPU)
* 1MB system flash (on STM32 CPU)
* 128kB EEPROM (external)
* 2MB user flash (external)
* SD card slot

### Connectivity
* Full-speed USB OTG (device/host)

### Power supply
* Powered by only two alkaline AAA batteries
* 10µA shutdown current consumption
* 100µA idle current consumption (with screen on)

### Keyboard
* 52 keys, including cursor keys

### Additional peripherals
* Real-Time Clock (on STM32 CPU)
* Pizeo buzzer

### Case
* 3D printed shells and laser cut front panel
* 112x138x18mm
* easy access to SWD debug port for hacking

More information is available on this wiki regarding the Geenie [circuit](geenie128-circuit) and [casing](geenie128-case).