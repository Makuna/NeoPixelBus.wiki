_**(please excuse the mess, this Wiki is still under construction)**_
# Overview
This is an Arduino Library that supports sending out data to update a series of color smart LEDs commonly known as NeoPixels.  This Wiki is for V2 of the library only, which replaces all previous different versions and branches.

## Supported Platforms
## Supported Pixels
# Objects exposed
## [NeoPixelBus object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object)
This object will be used to set colors on the pixels.  When constructed a "feature" and a "method" object must be supplied to define which pixels you are using and how they are updated.  

## [Color objects](https://github.com/Makuna/NeoPixelBus/wiki/Color-objects)
There are several color objects that can be used to define and blend colors.  While all can be directly used to set the pixel color, the RgbwColor can only be used with a NeoPixelBus that has been declared with NeoRgbw feature.

## NeoPixelAnimator object
(still under development)
This manages the animations for a single NeoPixelBus.  All time values are by default in milliseconds but can be changed by the timeScale argument on the constructor.
NOTE:  NeoPixelBus::Show() must still be called to push the color state to the physical NeoPixels.



