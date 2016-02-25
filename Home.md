_**(please excuse the mess, this Wiki is still under construction)**_

# Overview
This is an Arduino Library that supports sending out data to update a series of color smart LEDs commonly known as NeoPixels.  This Wiki is for [V2 Beta](https://github.com/Makuna/NeoPixelBus/tree/V2Beta) of the library only, which replaces all previous different versions and branches.

## Supported Platforms
* AVR 8 bit Arduino
* Esp8266 (ESP-01 must use NeoEsp8266UartMethod due to pin restrictions)
* Most Arm based Arduinos.

## Supported Pixels
* WS2811 & WS2812
* SK6812rgb and SK6812rgbw
* All one wire RGB pixels that use a the same transport as any of the above.

## [Examples](https://github.com/Makuna/NeoPixelBus/wiki/Examples)
There are several examples that will help you get started.  They range from simple to complex and are always a good reference.

## [NeoPixelBus object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object)
This object will be used to set colors on the pixels.  When constructed a "feature" and a "method" object must be supplied to define which pixels you are using and how they are updated.  

## [Color objects](https://github.com/Makuna/NeoPixelBus/wiki/Color-objects)
There are several color objects that can be used to define and blend colors.  While all can be directly used to set the pixel color, the RgbwColor can only be used with a NeoPixelBus that has been declared with NeoRgbw feature.

## [NeoPixelAnimator object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelAnimator-object)
This manages the timing and lifetime for animations.  It supplements the NeoPixelBus object to make it easy to create smooth asynchronous animations.



