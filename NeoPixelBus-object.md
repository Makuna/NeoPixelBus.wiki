(work in progress)

This object will be used to set colors on the pixels. When constructed a "feature" and a "method" object must be supplied to define which pixels you are using and how they are updated. 
```
NeoPixelBus<FEATURE, METHOD> strip(pixelCount, pixelPin);
```
Below is an example to create one for the AVR platform.  It will manage 16 pixels on pin 2.
```
NeoPixelBus<NeoGrbFeature, NeoAvr800KbpsMethod> strip(16, 2);
```
And this one will create on that is compatible with an ESP-01.  It will manage 32 pixels, but due to the method being hardware limited the pin value passed in is ignored.
```
NeoPixelBus<NeoGrbFeature, NeoEsp8266Uart800KbpsMethod> strip(32, 2);
```

# Features
These "feature" objects will be used to define what color order is used for the pixels and what color size (rgb, or rgbw).
Currently there are only a few sizes and color formats.  
If there is demand, support for others can easily be requested by creating an issue on GitHub.

## NeoGrbFeature
A three element color in the order of Green, Red, and then Blue. The most common three element format.

## NeoRgbwFeature
A four element color in the order of Red, Green, Blue, and then White. The most common four element format.

## NeoRgbFeature
A three element color in the order of Red, Green, and then Blue. Some older pixels used this.

## NeoBrgFeature
A three element color in the order of blue, Red, and then Green.

# Methods
These platform methods will define "how" the pixels are updated.  While primarily used to define how fast the data is sent out to support older pixels; for the Esp8266 it also defines the several methods required based on different form factors due to pin restrictions and exposed pins on the boards.  
Currently there are only AVR and Esp8266 methods available.  If there is demand, support for AVR or other Arduino platforms can be requested.

## NeoAvr800KbpsMethod
The NeoAvr800KbpsMethod is the standard one to use with most Arduino boards.  
This works with all Atmel AVR chips.  This work is directly taken from AdaFruit's NeoPixel library and all credit should go to them.

## NeoAvr400KbpsMethod
Same as NeoAvr800KbpsMethod but running at the older and slower data rate.  
This work is directly taken from AdaFruit's NeoPixel library and all credit should go to them.

## NeoEsp8266Dma800KbpsMethod
The NeoEsp8266Dma800KbpsMethod only supports the RDX0/GPIO3 pin.  The Pin value passed into the constructor is ignored.
This method uses very little CPU for actually sending the data to NeoPixels but it requires an extra buffer for the DMA to read from.  
Thus there is a trade off of CPU use versus memory use.  The extra buffer needed is four times the size of the primary pixel buffer.  
It also requires the use of the RDX0/GPIO3 pin which is not exposed on the ESP-01.  
Thanks to g3gg0.de for porting the initial DMA support from the original.  The original was located at https://github.com/cnlohr/esp8266ws2812i2s.  It has been modified dramatically since those originals but credit is due.

## NeoEsp8266Dma400KbpsMethod
Same as NeoEsp8266Dma800KbpsMethod but running at the older and slower data rate.

## NeoEsp8266Uart800KbpsMethod
NeoEsp8266Uart800KbpsMethod only supports the TXD1/GPIO2 pin.  The Pin value passed into the constructor is ignored.  
This method uses the CPU to manage a small hardware managed UART buffer to send the data to the NeoPixels.  Thus it requires more CPU overhead than the Dma method but it does NOT require an extra buffer.  Its main benefit is that it is usable on ESP-01.

## NeoEsp8266Uart400KbpsMethod
Same as NeoEsp8266Uart800KbpsMethod but running at the older and slower data rate.

## NeoEsp8266BitBang800KbpsMethod
NeoEsp8266BitBang800KbpsMethod supports any available pin between 0 and 15.  
This method uses only the CPU to send data to the NeoPixels.  But due to WiFi interrupts it is not stable when used with WiFi features of the Esp8266.  
It is not recommended to use this method except for comparing results with the other methods.

## NeoEsp8266BitBang400KbpsMethod
Same as NeoEsp8266BitBang800KbpsMethod but running at the older and slower data rate.