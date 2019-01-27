Represents the controller which communicates with the LED Pixel Strips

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

### SetLEDColor
```cs
void SetLEDColor(int ledID, Color color)
```
