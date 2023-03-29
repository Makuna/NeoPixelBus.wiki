The following are quick links to the APIs to all the objects with user callable methods.  There are a few "method" objects in the system that are used to construct other objects, but there is no need to call any of their exposed functions directly so they are not included in this list.

[NeoPixelBus](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object-API) - The primary interface to the NeoPixels.

[NeoPixelBusLg](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBusLg-object-API) - The primary interface to the NeoPixels that supports overall brightness and gamma support.

Color Objects - These objects are used to define and reference colors.
* [RgbColor](https://github.com/Makuna/NeoPixelBus/wiki/RgbColor-object-API)
* [RgbwColor](https://github.com/Makuna/NeoPixelBus/wiki/RgbwColor-object-API)
* [Rgb16Color](https://github.com/Makuna/NeoPixelBus/wiki/Rgb16Color-object-API)
* [Rgb48Color](https://github.com/Makuna/NeoPixelBus/wiki/Rgb48Color-object-API)
* [Rgbw64Color](https://github.com/Makuna/NeoPixelBus/wiki/Rgbw64Color-object-API)
* [HtmlColor](https://github.com/Makuna/NeoPixelBus/wiki/HtmlColor-object-API)
* [HslColor](https://github.com/Makuna/NeoPixelBus/wiki/HslColor-object-API)
* [HsbColor (aka HsvColor)](https://github.com/Makuna/NeoPixelBus/wiki/HsbColor-object-API)
* [SevenSegDigit](https://github.com/Makuna/NeoPixelBus/wiki/SevenSegDigit-object-API)

[NeoPixelAnimator](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelAnimator-object-API) - The primary interface for running animations.

[NeoGamma](https://github.com/Makuna/NeoPixelBus/wiki/NeoGamma-object) - Color correction for better gradient color matching.

Raster Objects - These objects are used to store images and render them to the NeoPixelBus.
* [NeoBuffer](https://github.com/Makuna/NeoPixelBus/wiki/NeoBuffer-object-API) - simple image buffer
* [NeoVerticalSpriteSheet](https://github.com/Makuna/NeoPixelBus/wiki/NeoVerticalSpriteSheet-object-API) - sprite image sheet
* [NeoBitmapFile](https://github.com/Makuna/NeoPixelBus/wiki/NeoBitmapFile-object-API) - bitmap file rendering object