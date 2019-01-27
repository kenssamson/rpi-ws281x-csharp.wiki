Main class exposed by the library. Controls the LED Pixel Strips.

### GetController
```cs
Controller GetController(ControllerType controllerType)
```
Parameter | Type | Description | Default | Example
--- | --- | --- | --- | ---
**controllerType** | [ControllerType](controller-type-enum) | Control mechanism used to drive the LEDs | PWM0 |PWM1

Get a reference to an existing [Controller](controller-class).  Returns **null** if the controller doesn't exist.