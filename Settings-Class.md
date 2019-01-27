Configuration Settings for initializing an LED Strip

### Constructors
[Settings](#class-constructor) | [CreateDefaultSettings](#static-constructor)

### Procedures
[SetGammaCorrection](#SetGammaCorrection) | [AddController](#AddController) | [GetController](#GetController)

---
## Constants

Name | Value | Description
--- | --- | ---
DEFAULT_TARGET_FREQ | 800000 | Target Frequency (aka Signal Rate) controls how fast the LED changes color
DEFAULT_DMA_CHANNEL | 10 | DMA channel used to communicate with the LED strip.
DEFAULT_GAMMA_CORRECTION | 2.8 | Adjust the appearence of some colors.
DEFAULT_COLOR_IN_MAX | 255 | Defines number of colors used when setting the LED
DEFAULT_COLOR_OUT_MAX | 255 | Defines number of colors the LED strip supports 

## Constructor

### Class Constructor
```cs
Settings(unit frequency, int dmaChannel)
```

Parameter | Description | Default | Example
--- | --- | --- | ---
**frequency** | Frequency (aka Signal Rate) controls how fast the LED changes colors.  A lower signal rate will cause the LEDs to change slower.  Recommended range is between 400kHz and 800kHz. | DMA_TARGET_FREQ | 800000
**dmaChannel** | DMA channel used to communicate with LED strip. The DMA channel should not be used by other devices or issues may occur. | DEFAULT_DMA_CHANNEL | 10

---
### Static Constructor
```cs
Settings Settings.CreateDefaultSettings()
```
Uses the default settings for frequency, dmaChannel, and gamma correction.

## Procedures

### SetGammaCorrection
```cs
bool SetGammaCorrection(float gamma, int max_in, int max_out)
```

Parameter | Description | Default | Example
--- | --- | --- | ---
**gamma** | Gamma correction factor used to correct how colors appear. A value of 1.0 or lower removes any gamma correction. | DEFAULT_GAMMA_CORRECTION | 2.8
**max_in** | Max for input color scale - .Net [Color](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.color?view=netcore-2.2) struct uses 8-bit colors. | DEFAULT_COLOR_IN_MAX | 255
**max_out** | Max for output color scale - some LED strips only support 7-bit colors, this should be set to 127 for those strips | DEFAULT_COLOR_OUT_MAX | 255

Returns **TRUE** if successful, other returns **FALSE**. This can only be called before device initialization.

Create a Gamma Correction Map that adjust the colors when using PWM to control the LED strips.  See [Gamma Correction Issue](https://learn.adafruit.com/led-tricks-gamma-correction/the-issue) for more information on the issue.  Gamma correction is not necessary when using PCM or SPI to control the LED Strips. 

---
### AddController
#### Option One
```cs
Controller AddController(int ledCount, Pin pin, StripType stripType, ControllerType controllerType, byte brightness, bool invert)
```
Parameter | Type | Description | Default | Example
--- | --- | --- | --- | ---
**ledCount** | int | Number of LEDs on strip | _required_ | 10
**pin** | [Pin](pin-enum) | Pin used to communicate with the strip | _required_ | Gpio18
**stripType** | [StripType](strip-type-enum) | Defines the ordering of the colors | Unknown | WS2811_STRIP_RGB
**controllerType** | [ControllerType](controller-type-enum) | Control mechanism used to drive the LEDs | PWM0 |PWM1
**brightness** | byte | Sets the brightness of the LEDs (0 = darkest, 255 = brightest) | 255 | 255
**invert** | bool | When using NPN transistor level shifts, set to true to invert the signal | false | true

#### Option Two
```cs
Controller AddController(ControllerType controllerType, int ledCount, StripType stripType)
```
Parameter | Type | Description | Default | Example
--- | --- | --- | --- | ---
**controllerType** | [ControllerType](controller-type-enum) | Control mechanism used to drive the LEDs | *required* |PWM1
**ledCount** | int | Number of LEDs on strip | _required_ | 10
**stripType** | [StripType](strip-type-enum) | Defines the ordering of the colors | Unknown | WS2811_STRIP_RGB

*Should only be used with 40-PIN models. Uses preferred GPIO pin based on controller type. Uses default values for non-listed options.*

Returns a new [Controller](controller-class) object if successful. Returns **null** if the object cannot be created or the device has already been initialized.

The LED strips can be controlled using various methods. Two LED strips can be controlled when using PWM. Only one strip can be controlled using PCM or SPI.  Before deciding which method to use, review the [limitations](https://github.com/jgarff/rpi_ws281x#limitations) of each outlined in the native library documentation.  You cannot use two controllers at the same time.

[^](#)

---
### GetController
```cs
Controller GetController(ControllerType controllerType)
```
Parameter | Type | Description | Default | Example
--- | --- | --- | --- | ---
**controllerType** | [ControllerType](controller-type-enum) | Control mechanism used to drive the LEDs | PWM0 |PWM1

Get a reference to an existing [Controller](controller-class).  Returns **null** if the controller doesn't exist.

<a href="https://github.com/kenssamson/rpi-ws281x-csharp/wiki/settings-class">Back To Top</a>
[^](#)