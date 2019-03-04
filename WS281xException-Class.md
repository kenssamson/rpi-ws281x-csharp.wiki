Used to catch any errors that occur in the native library code during initialization and rendering. The class is an extension of the .Net [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=netcore-2.2) class.

The following table lists the errors captured by this exception.

Error Number | Error Code | Error Message
---: | --- | ---
-1 | WS2811_ERROR_GENERIC | Generic failure
-2 | WS2811_ERROR_OUT_OF_MEMORY | Out of memory
-3 | WS2811_ERROR_HW_NOT_SUPPORTED | Hardware revision is not supported
-4 | WS2811_ERROR_MEM_LOCK | Memory Lock Failed
-5 | WS2811_ERROR_NMAP | nmap() failed
-6 | WS2811_ERROR_MAP_REGISTERS | Unable to map registers to userspace
-7 | WS2811_ERROR_GPIO_INPUT | Unable to initialize GPIO
-8 | WS2811_ERROR_PWM_SETUP | Unable to initialize PWM
-9 | WS2811_ERROR_MAILBOX_DEVICE | Failed to create mailbox device
-10 | WS2811_ERROR_DMA | DMA Error
-11 | WS2811_ERROR_ILLEGAL_GPIO | Selected GPIO not supported
-12 | WS2811_ERROR_PCM_SETUP | Unable to initialize PCM
-13 | WS2811_ERROR_SPI_SETUP | Unable to initialize SPI
-14 | WS2811_ERROR_SPI_TRANSFER | SPI transfer error

## Properties

* ws2811_return_t **ErrorNumber** - Error code returned by C library
* string **ErrorCode** - ws2811_return_t name as string

## Procedures

# GetErrorMessage
```cs
(static) string WS281xException.GetErrorMessage(ws2811_return_t return_code)
```
Returns the error message associated with the returned error code.

<details>
<summary><b>Example</b></summary>

```cs
try {
  ...
}
catch (WS281xException ex) {
  var errorMessage = WS281xException.GetErrorMessage(ex.ErrorNumber);
}
```

</details>

