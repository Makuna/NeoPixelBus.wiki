_**(please excuse the mess, this Wiki is still under construction)**_  

[Please see the FAQ for common questions and answers](https://github.com/Makuna/NeoPixelBus/wiki/FAQ).

# Overview
This is an Arduino Library that supports sending out data to update a series of color smart LEDs commonly known as NeoPixels.  This Wiki is for V2 of the library, which replaces all previous different versions and branches.  V2 now resides in the master branch.

## Supported Platforms
* AVR 8 bit Arduino
* Esp8266 (ESP-01 must use NeoEsp8266UartMethod due to pin restrictions)
* Most Arm based Arduinos.

## Supported Pixels
* WS2811 & WS2812
* SK6812rgb and SK6812rgbw (three and four channel pixels that have the extra white LED in them)
* All one wire RGB pixels that use a the same transport as any of the above.

## Smaller Code
The library was written to be small.  The template based coding pattern allows the compiler to produce smaller code while still supporting all the options.  This is important when you are working on smaller Arduinos like a Gemma.

This is the sketch output from the Adafruit's NeoPixel Library StrandTest example for Gemma platform.  Reasonably small and memory efficient.  
Arduino IDE 1.6.5  
```
Sketch uses 3,498 bytes (65%) of program storage space. Maximum is 5,310 bytes.
Global variables use 39 bytes of dynamic memory.
```
Arduino IDE 1.6.7  
```
Sketch uses 3,534 bytes (66%) of program storage space. Maximum is 5,310 bytes.
Global variables use 39 bytes of dynamic memory..
```

This is the sketch output from FastLED library on the same StrandTest example for the same Gemma platform.  Uses almost all the program space available and six times the memory of the Adafruit library.  
Arduino IDE 1.6.5  
```
Sketch uses 4,878 bytes (91%) of program storage space. Maximum is 5,310 bytes.
Global variables use 261 bytes of dynamic memory.
```
Arduino IDE 1.6.7  
```
Sketch uses 4,914 bytes (92%) of program storage space. Maximum is 5,310 bytes.
Global variables use 261 bytes of dynamic memory.
```

And this is the sketch output from this NeoPixelBus library on the same StrandTest example for the same Gemma platform.  532 more bytes of code are available and another 5 bytes of ram than the Adafruit library.  
Arduino IDE 1.6.5  
```
Sketch uses 2,966 bytes (55%) of program storage space. Maximum is 5,310 bytes.
Global variables use 34 bytes of dynamic memory.
``` 
Arduino IDE 1.6.7  
```
Sketch uses 3,002 bytes (56%) of program storage space. Maximum is 5,310 bytes.
Global variables use 34 bytes of dynamic memory.
```
 

## [Examples](https://github.com/Makuna/NeoPixelBus/wiki/Examples)
There are several examples that will help you get started.  They range from simple to complex and are always a good reference.

## [NeoPixelBus object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object)
This object will be used to set colors on the pixels.  When constructed a "feature" and a "method" object must be supplied to define which pixels you are using and how they are updated.  

## [Color objects](https://github.com/Makuna/NeoPixelBus/wiki/Color-objects)
There are several color objects that can be used to define and blend colors.  While all can be directly used to set the pixel color, the RgbwColor can only be used with a NeoPixelBus that has been declared with NeoRgbwFeature.

## [NeoPixelAnimator object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelAnimator-object)
This manages the timing and lifetime for animations.  It supplements the NeoPixelBus object to make it easy to create smooth asynchronous animations.  It also include NeoEase class that provides easing functions for animation curves.

## [NeoGamma object](https://github.com/Makuna/NeoPixelBus/wiki/NeoGamma-object)
The human eye perceives light levels differently than what the NeoPixels show. NeoPixels brightness levels are very linear so this object will convert them to the nonlinear so that what you see is what you expected.

## [Matrix Panels Support](https://github.com/Makuna/NeoPixelBus/wiki/Matrix-Panels-Support)
Some of the newest forms of NeoPixels are the matrix panels, coming in 8x8, 16x8, and larger.  The NeoTopology, NeoTiles, and NeoMosaic object with the help of the layout objects provide an easy (x,y) access to the pixels.
