⚠️ **IMPORTANT** ⚠️  
The ESP32 platforms requires hardware support to be able to reliably send the data stream.  
The ESP32 and the ESP32S2 both have some pins dedicated for input only.  The following NeoMethods are restricted to use only output pins.  
For the ESP32 all pins below 34 are output pins. You will still need to check your board to make sure any of these pins are available.  [Esp32 Dev Pin Map](https://docs.espressif.com/projects/arduino-esp32/en/latest/boards/ESP32-DevKitC-1.html#pin-layout)  
For the ESP32S2 all pins other than 46 are output pins.  Again, please check your specific board for available pins.  
The bitbang method has further restrictions in that it will only support pins below 32.  
If you notice any flickering related to network activity and/or high CPU load you might want to look into [ESP32 and RTOS tasks](https://github.com/Makuna/NeoPixelBus/wiki/ESP32-and-RTOS-Tasks)

## NeoEsp32I2s1800KbpsMethod
NeoEsp32I2s1800KbpsMethod supports any available pin below 34.  
This method uses i2s hardware support to send data to the NeoPixels.  Thus this method uses very little CPU for actually sending the data to NeoPixels but it requires an extra buffer for the I2s DMA to read from. Thus there is a trade off of CPU use versus memory use. The extra buffer needed is four times the size of the primary pixel buffer.

**NOTE:** The ESP32S2 and ESP32C3 only support one i2s hardware bus.  Thus you can only use the NeoEsp32I2s0*Method types.  
**NOTE:** The esp32 supports two i2s hardware buses.  The first one is left open for other uses.  If for some reason you need to use the first one, then use NeoEsp32I2s0800KbpsMethod instead.

## NeoEsp32I2s1400KbpsMethod
Same as NeoEsp32I2s1800KbpsMethod but running at the older and slower data rate.  

## NeoEsp32I2s1Ws2813Method
Same as NeoEsp32I2s1800KbpsMethod but has the longer delay required by these LEDs.  

## NeoEsp32Rmt# Methods
The NeoEsp32Rmt0800KbpsMethod is an example, the number following the Rmt is 0-7 providing 8 channels of the RMT hardware.  All the variants for different leds (Ws2812x, Ws12813, etc) are supported.

**NOTE:** The ESP32S2 only supports 4 channels of RMT hardware, so only channels 0-3 are available.  
**NOTE:** The ESP32C3 only supports 2 channels of RMT hardware, so only channels 0 and 1 are available.  

NeoEsp32Rmt# Methods supports any available pin below 34.  
These methods uses RMT hardware support to send data to the NeoPixels.  Thus this method uses very little CPU for actually sending the data to NeoPixels but it requires an extra buffer for hardware to read from. This extra buffer is the same size as the primary buffer.  Due to the use of a ISR to translate and fill the RMT hardware output buffer, there are many interrupts fired to keep that small output buffer filled.  Some have found this to be an issue when other features of their sketch also trigger a high volume of interrupts.  

## NeoEsp32BitBang800KbpsMethod
NeoEsp32BitBang800KbpsMethod supports any available pin below 32.  Even though 33 and 34 are also output pins, they are not supported.  

This method uses only the CPU to send data to the NeoPixels. But due to core interrupts it is not stable when used with more than a few pixels. It has been reported that using `xTaskCreatePinnedToCore()` will greatly help.   

It is not recommended to use this method except for comparing results with the other methods. For very short runs of pixels it may be possible to use this method without ill effects. If it fails, the pixels may not be correctly set. Use this instead of Neo800KbpsMethod to force your sketch to use the Bit Banging to send data.

## NeoEsp32BitBang400KbpsMethod
Same as NeoEsp32BitBang800KbpsMethod but running at the older and slower data rate.    

## NeoEsp32BitBangWs2813Method
Same as NeoEsp32BitBang800KbpsMethod but has the longer delay required these chips.  
 
