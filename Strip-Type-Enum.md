Different manufacturers of ws281x/sk6812 led pixel strips may use different ordering for the RGB data sent to the strip. Some versions also have a separate channel for white. Please refer to the manufacturers documentation to determine the type of strip.  The .Net [Color](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.color?view=netcore-2.2) struct stores in RGB order.  Selecting the correct Strip Type will transfer RGB colors to the proper sequence for the strip. 

IC | Enum | Color Order
--- | --- | ---
ws281x | WS2811_STRIP_RGB | Red-Green-Blue
| | WS2811_STRIP_RBG | Red-Blue-Green
| | WS2811_STRIP_GRB | Green-Red-Blue
| | WS2811_STRIP_GBR | Green-Blue-Red
| | WS2811_STRIP_BRG | Blue-Red-Green
| | WS2811_STRIP_BGR | Blue-Green-Red
sk6812 | SK6812_STRIP_RGBW | White-Red-Green-Blue
| | SK6812_STRIP_RBGW | White-Red-Blue-Green
| | SK6812_STRIP_GRBW | White-Green-Red-Blue
| | SK6812_STRIP_GBRW | White-Green-Blue-Red
| | SK6812_STRIP_BRGW | White-Blue-Red-Green
| | SK6812_STRIP_BGRW | White-Blue-Green-Red

There are also some generic options that use the most common sequence (GRB)

Enum | Same As | Color Order
--- | --- | ---
WS2812_STRIP | WS2811_STRIP_GRB | Green-Red-Blue
SK6812_STRIP | WS2811_STRIP_GRB | Green-Red-Blue
SK6812W_STRIP | SK6812_STRIP_GRBW | White-Green-Red-Blue

The test app includes an option called **Color wipe** where the strip is changed from red to green to blue. If the colors do not appear in the correct order or are different colors completely, you will need to change the Strip Type to find the correct one.

If no strip type is selected or if StripType.Unknown is selected, the native library will use the WS2811_STRIP_RGB option by default.