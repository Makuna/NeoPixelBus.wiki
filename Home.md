
Please consider donating to the cause.  
[![Donate](http://img.shields.io/paypal/donate.png?color=yellow)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6AA97KE54UJR4)

For quick questions jump on Gitter and ask away.  
[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Makuna/NeoPixelBus?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

# Overview
This is an Arduino Library that supports sending out data to update a series of color "smart LEDs" commonly known as NeoPixels and/or DotStars.  


[Please see the FAQ for common questions and answers](https://github.com/Makuna/NeoPixelBus/wiki/FAQ).  

Please read the [Adafruit NeoPixel Best Practices](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices) guide before connecting your NeoPixels, it will save you a lot of time and effort.

[The Quick Start Guide](https://github.com/Makuna/NeoPixelBus/wiki/Quick-Start-Guide) will lead you through getting it connected and working for the first time with some tips to help diagnose possible issues.  

[The API Reference](https://github.com/Makuna/NeoPixelBus/wiki/API-Reference) will just give you details of objects and methods available to you.

## Latest Features 
### (September 23rd, 2018)
* Better compatibility with newer made chips that no longer follow original specs

### (June 13th, 2018)
* Esp32 now supported with hardware.  

## Supported Platforms
* AVR 8 bit Arduino
* Esp8266 & Esp32 in hardware
* Most Arm based Arduinos.

## Supported Pixels
* WS2811, WS2812, WS2812b, WS2813, SK6812, & LC8812
* RGB and RGBW (in various color order)
* APA102
* All one and two wire RGB pixels that use the same transport as any of the above.


## Why this library?
There are multiple competing libraries, FastLED being the biggest.  
On ESP822, your choices main are:
* NeoPixelBus
    * Smaller than FastLED, more features and pixel support than esp8266_ws2812_i2s
    * Uses the DMA via the UART, avoiding interrupts (NMIs). FastLED uses interrupts which can be problematic if you use other code that relies on interrupts, or wifi (although FastLED allows other fast interrupts to fire in between pixel updates)
     * Supports RGBW pixels (not supported by the other 2 libraries)
* https://github.com/JoDaNl/esp8266_ws2812_i2s/ 
     * Uses I2S interface to drive Neopixels via DMA and without relying on the UART
     * Very basic/limited API, code is mostly a proof of concept
* FastLED
     * Very rich API, although at a cost of bigger library size
     * Identical API available across most arduino compatible CPUs
     * Interrupt driven on ESP8266, so it's sensitive to timing (not an issue on ESP32 which uses RMT)
* Adafruit::NeoPixel
     * Basic interrupt driven library which does not support any other interrupt driven code to work. Not recommended.

On ESP32, if you are ok with the bigger code size and different API, FastLED with RMT is likely a better bet as it supports 8 parallel channels for better refresh rate on bigger strings (useful past 256 pixels).
If you have 4096 pixels or more, you can use the 16 way output driver from Yves as described on this [on this page](http://marc.merlins.org/perso/arduino/post_2018-07-30_Building-a-64x64-Neopixel-Neomatrix-_4096-pixels_-running-NeoMatrix-FastLED-IR.html#esp32driver)

## [Projects based on this library](https://github.com/Makuna/NeoPixelBus/wiki/Project-References)
Here are a few of the projects that use this library.  They can often be a great source so you don't have to reinvent the wheel.  They maybe just the inspiration you need to make your project.  

## [Smaller Code](https://github.com/Makuna/NeoPixelBus/wiki/Smaller-Code)
This library was written to be small. The template based coding pattern allows the compiler to produce smaller code while still supporting all the options. This is important when you are working on smaller Arduinos like a Gemma.

## [Examples](https://github.com/Makuna/NeoPixelBus/wiki/Examples)
There are several examples that will help you get started.  They range from simple to complex and are always a good reference.

## [NeoPixelBus object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object)
This object will be used to set colors on the pixels.  When constructed a "feature" and a "method" object must be supplied to define which pixels you are using and how they are updated.  

## [Color objects](https://github.com/Makuna/NeoPixelBus/wiki/Color-objects)
There are several color objects that can be used to define and blend colors.  While all can be directly used to set the pixel color, the RgbwColor can only be used with a NeoPixelBus that has been declared with NeoRgbwFeature.

## [NeoPixelAnimator object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelAnimator-object)
This manages the timing and lifetime for animations.  It supplements the NeoPixelBus object to make it easy to create smooth asynchronous animations.  It also include NeoEase class that provides easing functions for animation curves.

## [NeoGamma object](https://github.com/Makuna/NeoPixelBus/wiki/NeoGamma-object)
The human eye perceives light levels differently than what the NeoPixels show. NeoPixels brightness levels are very linear so this object will convert them to a nonlinear spectrum so that what you see is what you expected.

## [Concentric Rings Support](https://github.com/Makuna/NeoPixelBus/wiki/Concentric-Rings-Support)
Some of the oldest forms of NeoPixels are the ring panels, coming in 12, 24, and larger.  When these are used together to form concentric rings they can provide some interesting visual displays.  The NeoRingTopology object provides an easy polar coordinate (ring, pixel) access to the concentric rings of pixels.

## [Matrix Panels Support](https://github.com/Makuna/NeoPixelBus/wiki/Matrix-Panels-Support)
Some of the newest forms of NeoPixels are the matrix panels, coming in 8x8, 16x8, and larger.  The NeoTopology, NeoTiles, and NeoMosaic object with the help of the layout objects provide an easy (x,y) access to the pixels.

## [Raster Image Support](https://github.com/Makuna/NeoPixelBus/wiki/Raster-Image-Support)
There is a series of objects that help manage images and render them onto the strip.  This makes it easy to work in paint programs and have that translate into your NeoPixel projects.  

## [Advanced Topics and Tutorials](https://github.com/Makuna/NeoPixelBus/wiki/Advanced-Topics-Tutorials)
A series of tutorials and discussions on advanced topics.  These include details on custom topography templates and animation techniques.