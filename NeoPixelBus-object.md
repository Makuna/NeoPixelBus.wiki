See [NeoPixelBus object API Reference](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object-API) for more details on the methods exposed.

This is the primary object that is used to set colors on the pixels. When constructed, a ["feature"](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object#neo-features) and a ["method"](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object#neo-methods) object must be supplied to define which pixels you are using and how they are updated. 
```
NeoPixelBus<FEATURE, METHOD> strip(pixelCount, pixelPin);
```
Below is an example to create one for most platforms.  It will manage 16 pixels on pin 2.  The pixels use the most common bus speed of 800Kbps, and the most common color order of Green, Red, and then Blue.
```
NeoPixelBus<NeoGrbFeature, Neo800KbpsMethod> strip(16, 2);
```
For the Esp8266 platforms, you can omit the pin argument as it is ignored.  This is due to hardware support that doesn't allow for selecting a pin.
```
NeoPixelBus<NeoGrbFeature, Neo800KbpsMethod> strip(16);
```

If you want to drive DotStars instead, use the following to create a bus that uses hardware SPI.
```
NeoPixelBus<DotStarBgrFeature, DotStarSpiMethod> strip(32);
```
If you want to drive DotStars using software SPI, use the following to create a bus and provide the pins for clock and data lines.
```
NeoPixelBus<DotStarBgrFeature, DotStarMethod> strip(32, clockPin, dataPin);
```

# Neo Features
These "feature" objects will be used to define what color order is used for the pixels and what color size (rgb, or rgbw).
Currently there are only a few sizes and color formats.  
**If you do not see what you require, request it by creating an issue on GitHub.**

## NeoGrbFeature
A three element color in the order of Green, Red, and then Blue. The most common three element format.  This is used for SK6812(grb), WS2811, and WS2812.

## NeoGrbwFeature
A four element color in the order of Green, Red, Blue, and then White. A common four element format.  This is used for SK6812rgbw pixels that have the separate white led in them. 

## NeoRgbFeature
A three element color in the order of Red, Green, and then Blue. Some older pixels used this.  Also used by pixels that come in a traditional LED shape rather than the surface mount chip we often see today.

## NeoRgbwFeature
A four element color in the order of Red, Green, Blue, and then White. A common four element format.  

## NeoBrgFeature
A three element color in the order of Blue, Red, and then Green.

## NeoRbgFeature
A three element color in the order of Red, Blue, and then Green.

# Custom Features
These "feature" objects are used in parallel with specific "methods".  

## DotStar Features
These "feature" objects will be used to define what color order is used for the pixels and what color size (rgb, or rgbw).
Currently there are only a few sizes and color formats.  
These are only used with DotStar methods.   
**If you do not see what you require, request it by creating an issue on GitHub.**  

### DotStarBgrFeature
A three element color in the order of Blue, Green, and then Red.  Used only with DotStar methods.

### DotStarLbgrFeature
Similar to the DotStarBgrFeature, except that it exposes the DotStar feature of a "luminance" value of 0-31.  This will require the use of the RgbwColor object and the W element must be set to provide a luminance override on the pixel.  
NOTE:  Use of any luminance other than 31 will cause the update rate on the LEDs to be slowed, and thus not useful for POV displays.

### DotStarGrbFeature
A three element color in the order of Green, Red, and then Blue.  Used only with DotStar methods.  

### DotStarLgrbFeature
Similar to the DotStarGrbFeature, except that it exposes the DotStar feature of a "luminance" value of 0-31.  This will require the use of the RgbwColor object and the W element must be set to provide a luminance override on the pixel.
NOTE:  Use of any luminance other than 31 will cause the update rate on the LEDs to be slowed, and thus not useful for POV displays. 

## Tm1814 Features
These "feature" objects will be used to define what color order is used for the pixels and what color size (rgb, or rgbw).
Currently there are only a few sizes and color formats.  
These are only used with Tm1814 methods.  
**If you do not see what you require, request it by creating an issue on GitHub.**  

### NeoWrgbTm1814Feature
A four element color in the order of White, Red, Green, and then Blue.  
This will require that you apply settings that define the power usage of your LEDs.  You can set this after calling `Begin()` by using the following code snippit.  The values are in 1/10th milliamps and should be updated to the rating of your LEDs.  
```
strip.SetPixelSettings(NeoTm1814Settings(165,165,165,165));
```

# Neo Methods
These platform methods will define "how" the pixels are updated.  While primarily used to define how fast the data is sent out to support older pixels; for the Esp8266 it also defines the several methods required based on different form factors due to pin restrictions and exposed pins on the boards.  

## Neo800KbpsMethod
The Neo800KbpsMethod _was_ the standard one to use with most Arduino boards and for most NeoPixel LED models.  
It is now recommended to use the newer LED model specific methods, like NeoWs2811xMethod.  
On the Esp8266 using this Method has a Pin restriction. Please review [NeoEsp8266Dma800KbpsMethod](https://github.com/Makuna/NeoPixelBus/wiki/ESP8266-NeoMethods#neoesp8266dma800kbpsmethod) for details.

## Neo400KbpsMethod
Same as Neo800KbpsMethod but running at the older and slower data rate.  It will be very rare that you need to use this method.  

## NeoPixel LED model specific Methods 
Use one of these methods that are more specific to the NeoPixel LED model that you have.  

 **NeoWs2811Method** - This method is meant to be used with the external chip Ws2811 that drives separate LEDs.  You will see a surface mount chip mounted on the strip.   
 **NeoWs2812Method** - This method has a short reset time compared to NeoWs2812xMethod, saving 250us per frame. But it is primarily compatible with older model LEDs.   
 **NeoWs2812xMethod** - WS2812b or other latter variances to the WS2812.    
 **NeoWs2813Method** - While the name is more specific, there is no difference between this and NeoWs2812xMethod.  
 **NeoSk6812Method** - This method has a short reset time compared to NeoWs2812xMethod, saving 220us per frame.  
 **NeoLc8812Method** - This method has a short reset time compared to NeoWs2812xMethod, saving 220us per frame.  
 **NeoApa106Method** - This method has a short reset time and pulse lengths that sit between 800Kbps and 400Kbps bus speeds that are commonly found.  
 **NeoTm1814Method** - This method is specific to Tm1814 unique protocol and must be used with the Tm1814 features.  

## Platform specific Methods
In most cases the above should be all the methods you need to use for all platforms.  In a few cases, there are alternative methods that are useful to use on some platforms.  Below are links to the platform specific methods.
* [Esp32 Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/ESP32-NeoMethods)
* [Esp8266 Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/ESP8266-NeoMethods)
* [Nano 33 BLE (NRF52840) Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/Nano-33-BLE-NeoMethods)

# DotStar Methods
These platform methods will define "how" the pixels are updated.  

## DotStarSpiMethod
This method should only be used with DotStar color features.  
It will use the available hardware SPI support for the board you build with.  
Generally the clock and data pins are not changeable for hardware support and thus the Pins argument is omitted on the constructor.  If the pins are changeable like on the ESP32, then provide the pins to `Begin`.  
The hardware pins on the board are often labeled as MOSI for data, and MSCLK or CLK for the clock.

The default SPI clock speed is 10MHz.  To use another clock speed, choose one of the following instead of `DotStarSpiMethod`:

```
DotStarSpi40MhzMethod
DotStarSpi20MhzMethod
DotStarSpi10MhzMethod
DotStarSpi2MhzMethod
DotStarSpi1MhzMethod
DotStarSpi500KhzMethod
```

## DotStarMethod
This method should only be used with DotStar color features.  It will use two provided pins for clock and data to implement a software SPI.

## Platform specific Methods
In most cases the above should be all the methods you need to use for all platforms.  In a few cases, there are alternative methods that are useful to use on some platforms.  Below are links to the platform specific methods.
* [Esp32 Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/ESP32-DotStar-Methods)


