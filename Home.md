_For those projects that rely on NeoPixelBus, please consider sponsoring my work by using the GitHub Sponsor feature above_.

Please consider donating to the cause.  
[![Donate](https://img.shields.io/badge/paypal-donate-yellow.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6AA97KE54UJR4)


[Please see the FAQ for common questions and answers](https://github.com/Makuna/NeoPixelBus/wiki/FAQ).  

For quick questions and support:  
* [Try the new Github Discussions](https://github.com/Makuna/NeoPixelBus/discussions)  
* [Discord NeoPixelBus Invitation](https://discord.gg/c6FrysvZyV) or if you are already a member of [Discord Server NeoPixelBus](https://discord.com/channels/789177382221119519/789177382221119521)
* Or jump on Gitter   
[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Makuna/NeoPixelBus?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

[Wiki Work List](https://github.com/Makuna/NeoPixelBus/wiki/Wiki-Work-List) - This library has a ton of features; while a great amount of effort has been spent on creating and maintaining this Wiki; it may become out of date in parts.  If you find something incorrect, update it or navigate to the work list page make a note of it.  

# Overview
This is an Arduino Library that supports sending out data to update a series of color "smart LEDs" commonly known as NeoPixels and/or DotStars.  

Please read the [Adafruit NeoPixel Best Practices](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices) guide before connecting your NeoPixels, it will save you a lot of time and effort.

[The Quick Start Guide](https://github.com/Makuna/NeoPixelBus/wiki/Quick-Start-Guide) will lead you through getting it connected and working for the first time with some tips to help diagnose possible issues.  

[The API Reference](https://github.com/Makuna/NeoPixelBus/wiki/API-Reference) will just give you details of objects and methods available to you.

## Latest Features  
### (Nov 7th, 2023)
* Rgbww80Color (16 bits per color element, RGB with Warmer White and Cooler White)
* SM16825 chip support (Govee Outdoor Pro)
* GS1903 on ESP32 chip support
* Bug Fixes

### (June 27th, 2023)
- MBI6033 two wire LED support
- APA106 (600Kbps) for 16Mhz AVR uC
- New Feature to support RGB with warmer white AND cooler white LEDs (RgbwwColor & GrbcwxFeature)
- 16 Bits per element Colors have an 8bit DIM/Brighten
- Major Refactor color features to reduce code duplication and make it easier to add new color order variants.
- Extended the Color Features variants to include all variants for Rgb, Rgbw, Rgb48, and Rgbw64
- Bug Fixes

### (April 11th, 2023)
* SM16716 support
* RGBWxx Color Feature
* Run-time calculated Gamma Table 
* Source file reorganization and cleanup
* ESP8266 DMA Timing Tweaking to remove glitches
* CIE Lab Gamma Equation
* Linear blend by uint8_t supported

### (February 9th, 2023)  
- Gamma Table method supports 16 bit color elements  
- Bug fixes  

### (February 2nd, 2023)
- ESP32/ESP32S2 I2S x8/x16 Parallel channel support
- LGT8F328P support (32mhz AVR)
- ESP32-S3 RMT support
- WS2816

## Supported Platforms
* AVR 8 bit Arduino including LGT8F328P 32Mhz
* Esp8266, Esp32, Nano 33 BLE in hardware
* Many Arm based Arduinos.

## Supported Pixels
* RGB, RGBW, RGBWW, and RGBWWW (in various color order and bit depths and channel patterns)
* All one and two wire RGB pixels that use the same transport as any of the below.  

### NeoPixels, one data wire
* WS2811, WS2812, WS2812b, WS2813, WS2816, WS2821
* APA 106
* SK6812
* LC8812
* TM1814 
* UCS8903 & UCS8904
* SM168xx
* DMX512

### DotStars, two wire, one data and one clock
* APA102 
* SK9822
* LPD6803
* LPD8806
* WS2801
* P9813
* SM16716
* MBI6033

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