
Please consider donating to the cause.  
[![Donate](https://img.shields.io/badge/paypal-donate-yellow.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6AA97KE54UJR4)

For quick questions and support:  
* [Try the new Github Discussions](https://github.com/Makuna/NeoPixelBus/discussions)  
* [Discord NeoPixelBus Invitation](https://discord.gg/c6FrysvZyV) or if you are already a member of [Discord Server NeoPixelBus](https://discord.com/channels/789177382221119519/789177382221119521)
* Or jump on Gitter   
[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Makuna/NeoPixelBus?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

# A Note On Wiki Accuracy
This library has a ton of features; while a great amount of effort has been spent on creating and maintaining this Wiki; it maybe become out of date in parts.  If you find something incorrect, update it or make a note in this section at least.  
### Items to be addressed:
*  QuickStart guide needs to be finished
*  The new NeoPixelBus_Channel is not documented yet
*  The new SPI dynamic speed features are not documented yet
*  LPD8806 & LPD8803 features and methods are not documented yet  
*  P9813 features and methods are not documented yet
*  TM1914 features are not documented yet
*  NeoSegmentBus, features and methods are not documented yet

# Overview
This is an Arduino Library that supports sending out data to update a series of color "smart LEDs" commonly known as NeoPixels and/or DotStars.  


[Please see the FAQ for common questions and answers](https://github.com/Makuna/NeoPixelBus/wiki/FAQ).  

Please read the [Adafruit NeoPixel Best Practices](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices) guide before connecting your NeoPixels, it will save you a lot of time and effort.

[The Quick Start Guide](https://github.com/Makuna/NeoPixelBus/wiki/Quick-Start-Guide) will lead you through getting it connected and working for the first time with some tips to help diagnose possible issues.  

[The API Reference](https://github.com/Makuna/NeoPixelBus/wiki/API-Reference) will just give you details of objects and methods available to you.

## Latest Features  
### (October 10th, 2021)
* UCS8903 (RGB) & UCS8904 (RGBW) LEDs support

### (June 13th, 2021)  
* ESP32C3 supported
* ESP8266 Arduino Board support v3 release supported (work around in place for IRAM attribute GCC bug)
* TM1914

### (March 21st, 2021)
* ESP32 I2S method is functional again
* SPI methods now support the ability to dynamically set the speed
* TM1829
* TX1812
* NeoSegment improvements for using WS2811 chips to drive 7 Segment LEDs directly

### (January 31st, 2021)
* Dynamic Bus Channels for hardware that supports it (arrays of NeoPixelBus)
* LPD6803 support  
* APA106 timing tuning  
* Rgb16Color (565 16 bit color) and Rgb48Color (48 bit color) objects
* General bug fixes

### (March 28th, 2020)
* P9813 support

### (March 27th, 2020)
* SK9822 support
 
### (January 10th, 2020)
* WS2801 specific feature and method

### (December 9th, 2019)
* Nano 33 BLE hardware async support

### (October 17th, 2019)
* Inverted signal support, makes it easy for a cheap and simple level shifter 
* Ws2811 specific method
* Esp32 RMT Ch6 now the default on Esp32 platform (due to bug in i2s in core)

### (September 25th, 2019)
* LPD8806 support 
* NeoPixelSegmentBus - series of seven segment displays driven by WS2811s

### (September 1st, 2019)
* APA 106 support

### (June 9th, 2019)
* Esp32 now supported with RMT hardware.

## Supported Platforms
* AVR 8 bit Arduino
* Esp8266, Esp32, Nano 33 BLE in hardware
* Most Arm based Arduinos.

## Supported Pixels
* RGB and RGBW (in various color order)
* All one and two wire RGB pixels that use the same transport as any of the below.  

### NeoPixels, one data wire
* WS2811, WS2812, WS2812b, WS2813
* APA 106
* SK6812
* LC8812
* TM1814 

### DotStars, two wire, one data and one clock
* APA102 
* SK9822
* LPD6803
* LPD8806
* WS2801
* P9813

## [Using this library in a proprietary application](https://github.com/Makuna/NeoPixelBus/wiki/Library-Comercial-Use)  
Using this Library as part of a closed application with its current license is tricky.  But it can be accomplished.


## [Library Comparisons](https://github.com/Makuna/NeoPixelBus/wiki/Library-Comparisons)
Why use this library over another?  The section linked here are the top level unique features/issues to the most common libraries to help you choose.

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