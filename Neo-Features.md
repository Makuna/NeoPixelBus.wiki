Below you will find the list of Neo Features.  They should only be used with Neo Methods.  While an attempt has been made to keep this list up to date, new features may not be listed.  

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

## NeoWrgbTm1814Feature
These is only used with Tm1814 methods. 
A four-element color in the order of White, Red, Green, and then Blue.  
This will require that you apply settings that define the power usage of your LEDs.  You can set this after calling `Begin()` by using the following code snippit.  The values are in 1/10th milliamps and should be updated to the rating of your LEDs.  
```
strip.SetPixelSettings(NeoTm1814Settings(165,165,165,165));
```