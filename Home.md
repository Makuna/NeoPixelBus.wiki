_**(please excuse the mess, this Wiki is still under construction)**_
# Overview
This is an Arduino Library that supports sending out data to update a series of color smart LEDs commonly known as NeoPixels.  This Wiki is for V2 of the library only, which replaces all previous different versions and branches.

## Supported Platforms
## Supported Pixels
# API
## [NeoPixelBus object](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object)
This object will be used to set colors on the pixels.  When constructed a "feature" and a "method" object must be supplied to define which pixels you are using and how they are updated.  

### Color objects
There are several color objects that can be used to define and blend colors.  While all can be directly used to set the pixel color, the RgbwColor can only be used with a NeoPixelBus that has been declared with NeoRgbw feature.

#### RgbColor object
This represents a color as RGB model and exposes useful methods to manipulate colors.  This is the native color used and is the most efficient.
The color components are Red, Green, and Blue.

#### RgbwColor object
This represents a color as RGBW model and exposes useful methods to manipulate colors.  This is the native color used and is the most efficient.
The color components are Red, Green, Blue, and White.
This can only be used with NeoPixelBus that was declared with a four element color feature like NeoRgbw.

#### HslColor object
This represents a color as HSL model and exposes useful methods to manipulate colors.  While not the native color used, the extra overhead will be offset by intuitive color components and effects.
The color components are Hue, Saturation, and Lightness, in the range of 0.0 to 1.0.
To darken the color, just reduce the L property and to brighten the color, just increase the L property.
To randomly pick a color, just randomly pick a Hue and leave Saturation and Lightness the same.

## NeoPixelAnimator object
(still under development)
This manages the animations for a single NeoPixelBus.  All time values are by default in milliseconds but can be changed by the timeScale argument on the constructor.
NOTE:  NeoPixelBus::Show() must still be called to push the color state to the physical NeoPixels.



