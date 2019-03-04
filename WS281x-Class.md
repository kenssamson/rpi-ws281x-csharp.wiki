Main class exposed by the library. Controls the LED Pixel Strips. Implements IDisposable.

### Procedures
[GetController](#getcontroller) | [Render](#render) | [Reset](#reset) | [SetAll](#setall)

## Constructor

```cs
WS281x(Settings settings)
```
Parameter | Type | Description
--- | --- | ---
settings | [Settings](settings-class) | Configuration settings for the LED Pixel Strip(s)

Initializes the device using the provided settings. Throws a [WS281xException](ws281xexception-class) if an error occurs during the initialization.

<details>
<summary><b>Example</b></summary>

```cs
Settings settings = Settings.CreateDefaultSettings();
settings.AddController(ControllerType.PWM0, 10);

using(WS281x device = new WS281x(settings)) { }
```

</details>


## Procedures

### GetController
```cs
Controller GetController(ControllerType controllerType)
```
Parameter | Type | Description | Default | Example
--- | --- | --- | --- | ---
**controllerType** | [ControllerType](controller-type-enum) | Control mechanism used to drive the LEDs | PWM0 |PWM1

Get a reference to an existing [Controller](controller-class).  Returns **null** if the controller doesn't exist.

<details>
<summary><b>Example</b></summary>

```cs
Controller controller = device.GetController(ControllerType.PWM0);
```

</details>


---
### Render
```cs
Render(bool force)
```
Parameter | Type | Description | Default
--- | --- | --- | ---
**force** | boolean | Set to **true** to force Rendering LEDs | false

Applies any changes made to the controllers and updates LED Pixel Strips to show the result. Throws a [WS281xException](ws281xexception-class) if an error occurs during the rendering.

<details>
<summary><b>Example</b></summary>

```cs
device.GetController(ControllerType.PWM0).SetLED(0, Color.Blue);
device.Render()
```

</details>


---
### Reset
```cs
Reset()
```
Turns off all LEDs.

---
### SetAll
```cs
SetAll(Color color)
```
Parameter | Type | Description 
--- | --- | ---
color | [Color](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.color?view=netcore-2.2) | Color to apply

Sets all LEDs to the specified Color.
