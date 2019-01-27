This library can control the LED Pixel strips using three methods: PWM, PCM, and SPI.  Each one has it's advantages and disadvantages.  Please reference the [native library documentation](https://github.com/jgarff/rpi_ws281x#gpio-usage) for more details on how to decide which method is best for your setup.  The associated GPIO Pins are for Raspberry Pi's with 40-PIN headers. Please see the [Pin Enum](pin-enum) for alternative Pin names.

Enum | Description | GPIO Pin(s)
--- | --- | ---
PWM0 | Pulse Width Modulation on Channel 1 | 12 or 18
PWM1 | Pulse Width Modulation on Channel 2 | 13 or 19
PCM | Pulse-Code Modulation on Channel 1 | 21
SPI | Serial Peripheral Interface on Channel 1 | 10