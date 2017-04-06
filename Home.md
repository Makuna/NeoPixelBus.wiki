
Please consider donating to the cause.  
[![Donate](http://img.shields.io/paypal/donate.png?color=yellow)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6AA97KE54UJR4)

For quick questions jump on Gitter and ask away.  
[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Makuna/NeoPixelBus?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

# Overview
This is an Arduino Library that supports sending out data to update a series of color "smart LEDs" commonly known as NeoPixels and/or DotStars.  


[Please see the FAQ for common questions and answers](https://github.com/Makuna/NeoPixelBus/wiki/FAQ).  

Please read the [Adafruit NeoPixel Best Practices](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices) guide before connecting your NeoPixels, it will save you a lot of time and effort.

[Just want to see the API Reference?](https://github.com/Makuna/NeoPixelBus/wiki/API-Reference) 

## Latest Features (April 5th, 2017)
* Esp32 now supported!  The current default method is a bit bang method.  Hardware support coming soon.  
* Reorganized the examples to make a less cluttered menu.  

## Latest Features (December 11th, 2016)
* [NeoPixelBrightnessBus](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBrightnessBus-object) - supports applying an overall brightness to the entire strip.

## Latest Features (November 9th, 2016)
* DotStar (APA102) hardware SPI method now runs significantly faster.  Five times faster on ESP8266 and twice as fast on AVR.

## Latest Features (September 1st, 2016)
* DotStar (APA102) support.
* HslColor and HsbColor now includes a Bilinear blend methods.

## Latest Features (July 3rd, 2016)
* [NeoEsp8266AsyncUart800KbpsMethod](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object#neoesp8266asyncuart800kbpsmethod) - This Esp8266 specific method uses the UART interrupt to read from a secondary buffer to send the data to the NeoPixels. It requires very little CPU overhead but does require an extra buffer similar to the Dma method.
* [HtmlColor::Parse](https://github.com/Makuna/NeoPixelBus/wiki/HtmlColor-object-API#size_t-parseconst-char-name-size_t-namesize) will parse a string looking for standard Html/CSS3 color names and values.
* [HtmlColor::ToString](https://github.com/Makuna/NeoPixelBus/wiki/HtmlColor-object-API#size_t-tostringchar-buf-size_t-bufsize-const) and [HtmlColor::ToNumericalString](https://github.com/Makuna/NeoPixelBus/wiki/HtmlColor-object-API#size_t-tonumericalstringchar-buf-size_t-bufsize-const) will convert the color to a standard Html/CSS3 color names.

## Supported Platforms
* AVR 8 bit Arduino
* Esp8266 & Esp32
* Most Arm based Arduinos.

## Supported Pixels
* WS2811 & WS2812
* SK6812rgb and SK6812rgbw (three and four channel pixels that have the extra white LED in them)
* APA102
* All one and two wire RGB pixels that use the same transport as any of the above.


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