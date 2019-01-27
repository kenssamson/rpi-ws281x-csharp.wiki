The Pins that can be used are limited by the hardware of the Pi and are based on the selected [Controller](controller-type-enum) used to drive them (PWM, PCM or SPI). Please reference the [native library documentation](https://github.com/jgarff/rpi_ws281x#gpio-usage) if you are using an older Pi board.  The follow table maps the Pins used by the various methods for the Raspberry Pi B+ and newer (i.e. all boards with 40 PINS). The two PWM controllers each have two pins mapped to them. The first pin listed is the preferred Pin.

Controller | GPIO | WiringPI | Physical
--- | --- | --- | ---
PWM0 | Gpio18 | WiPi1 | Phys12
| | Gpio12 | WiPi26 | Phys32
PWM1 | Gpio13 | WiPi23 | Phys33
| | Gpio19 | WiPi24 | Phys35
PCM | Gpio21 | WiPi29 | Phys40
SPI | Gpio10 | WiPi12 | Phys19