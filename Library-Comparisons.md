There are multiple competing libraries, FastLED being the biggest and Adafruit NeoPixel being the most common for beginners.  

On ESP8266, your primary choices are:
* NeoPixelBus
    * Smaller than FastLED, more features and pixel support than esp8266_ws2812_i2s
    * On Esp8266 you can choose i2s DMA or UART, both avoiding interrupts (NMIs). FastLED uses interrupts which can be problematic if you use other code that relies on interrupts, or wifi (although FastLED allows other fast interrupts to fire in between pixel updates)
     * Supports RGBW pixels (not supported by the other 2 libraries) https://github.com/JoDaNl/esp8266_ws2812_i2s/ 
     * Uses I2S interface to drive Neopixels via DMA providing an asynchronous update.
     * Can use UART both in a synchronous and asynchronous model, but asynchronous limits the use of other UART libraries.
     * Low level API with other features exposed by external classes.
     * Pins available for use varies by platform due to hardware limitations.  
     * ESP32 support for using both RMT and i2s.  RMT timing currently is sensitive to high interrupt frequency due to issues in the Core.  
* FastLED
     * Very rich API, although at a cost of large code and memory size
     * Interrupt driven on ESP8266, so it's sensitive to timing.  
     * ESP32 support uses RMT which currently is sensitive to timing.  
* Adafruit::NeoPixel
     * Basic bit bang and interrupt driven library which does not support any other interrupt driven code to work. Not recommended.

On ESP32, both FastLED and NeoPixelBus can provide more than one channel/bus.  FastLED primarily uses RMT to support 8 parallel channels.  NeoPixelBus now supports the RMTs 8 channels and two more channels using i2s.  Parallel channels provides for better refresh rate on longer strings (useful past 256 pixels).  But do note that the latest cores have issues with high interrupt frequency causing timing issues.  
Further, if you have 4096 pixels or more, you can use the 16 way output driver from Yves as described [on this page](http://marc.merlins.org/perso/arduino/post_2018-07-30_Building-a-64x64-Neopixel-Neomatrix-_4096-pixels_-running-NeoMatrix-FastLED-IR.html#esp32driver)