Allows for easy updating to the LED Pixel Strip connected to the controller.  Changes made to the LED strip are performed the next time the Render(ws281x-class#render) procedure in the device classed is executed.

### Procedures
[SetAllColor](#SetAllColor) | [SetLEDColor](#SetLEDColor) | [Reset](#Reset)

---
## Properties

Name | Type | Description
--- | --- | ---
Pin | [Pin](pin-enum) | Pin used to connect to the LED strip (*Read Only*)
ControllerType | [ControllerType](controller-type-enum) | Type of controller being used to control the LED Strip (*Read Only*)
LEDs | Collection<[LED](led-class)> | Collection of LEDs being controlled
LEDCount | int | Number of LEDs being controlled (*Read Only*)
StripType | [StripType](strip-type-enum) | LED Strip type and color order (*Read Only*)
Brightness | byte | Controls the brightness of the LEDs  (0 = darkest, 255 = brightest)
Invert | bool | Indicates if the signal is being inverted when sent to the LED Strip (*Read Only*)

## Procedures

### SetAllColor
```cs
void SetAllColor(Color color)
```
Parameter | Description
--- | ---
color | The [Color](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.color?view=netcore-2.2) to be applied to the all the LEDs

Applies the Color value to all the LEDs on the strip. Execute the [Render](ws281x-class#render) procedure in the device class to apply the change.

---
### SetLEDColor
```cs
void SetLEDColor(int ledID, Color color)
```
Parameter | Description
--- | ---
ledID | the LED to be updated with the new color (0 based index)
color | The [Color](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.color?view=netcore-2.2) to be applied to the selected LED

Applies the Color value to the selected LED on the strip. Execute the [Render](ws281x-class#render) procedure in the device class to apply the change.

---
### Reset
```cs
void Reset()
```

Turns off all the LEDs on the strip. Execute the [Render](ws281x-class#render) procedure in the device class to apply the change.

