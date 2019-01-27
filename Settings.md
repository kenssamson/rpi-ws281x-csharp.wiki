# Settings Class
Contains the configuration information for controlling the LEDs.

[Home](https://github.com/kenssamson/rpi-ws281x-csharp/wiki)
## Properties

### Target Frequency 
Refer to the LED Strip documentation to determine the proper Signal rate. The basic range should be somewhere between 400kHz and 800kHz.  **The default is 800kHz.** This value is stored in Hz so 800000 is 800kHz.  The lower the Signal Rate, the slower the pulse rate for the LEDs. When connecting an LED directly to the device, the default value works fine.

### DMA Channel
Refer to the LED Strip documentation to determine if it requires a specific DMA Channel to use. For example, **using DMA channel 5 [will cause](https://github.com/jgarff/rpi_ws281x/issues/224) filesystem corruption** on the Raspberry Pi 3 Model B.  ***The default channel is 10.*** This should be safe for the current version of the boards but may change in future releases.

### Gamma Correction
Using PWM to control the color of the LED can cause some colors to not appear correctly.  Gamma correction adjusts the brightness of the colors so our eyes can detect the color.  There is great documentation about the issue and the fix on the adafruit.com website - [LED Tricks: Gamma Correction](https://learn.adafruit.com/led-tricks-gamma-correction/).  This value adjust the amount of brightness.  A value of 1.0 will turn off gamma correction. **The default is 2.8.**

## Procedures

### CreateDefaultSettings()
Using this static method will configure the device to use the default settings.
* Target Frequency: 800 kHz
* DMA Channel: 10
* Gamma Correction Factor: 2.8


