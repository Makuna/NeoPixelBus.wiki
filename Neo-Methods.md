There is a large selection of NeoPixel Methods to pick from.  They should only be used with Neo Features.  The names of them come in two varieties: the basic and the platform specific named.  Each with an optional "Inverted" version.

### The basic named:  
**"Neo\<insert LED name\>Method"**  
Simply insert the model name of your LED between "Neo" and "Method" and more than likely you will find a method that works for you.  
* Neo**Ws2812x**Method - (WS2812a, WS2812b, WS2812c, etc) The most compatible and if yours isn't listed below a good first selection.  
* Neo**Ws2812**Method - (WS2812) An older model pre WS2812b. 
* Neo**Ws2813**Method - (WS2813)
* Neo**Ws2811**Method - (WS2811) Standalone chip.  Also used with a SevenSegmentFeature when several drive a 7-segment LED.
* Neo**Ws2816**Method - (WS2816) 16-bit color elements, make sure to use NeoGrbWs2816Feature.
* Neo**Sk6812**Method - (SK6812) A RGBW variant, make sure to use a RGBW color feature.  
* Neo**Lc8812**Method - (LC8812)
* Neo**Apa106**Method - (APA106)
* Neo**Tx1812**Method - (TX1812)
* Neo**Tm1814**Method - (TM1814) A RGBW variant, used with NeoWrgbTm1814Feature.
* Neo**Tm1914**Method - (TM1914) used with NeoRgbTm1914Feature.
* Neo**Tm1829**Method - (TM1829) 
* Neo**400Kbps**Method - old slower speed standard that started this all.

And each of the above will often come in inverted versions that will invert the output signal for the use a simple level shifter solution.  Here are just a few examples...  
* Neo**Ws2812xInverted**Method - (WS2812a, WS2812b, WS2812c, etc)  Inverted
* Neo**Tx1812Inverted**Method - (TX1812) Inverted

#### Note for ESP32

By default NeoPixelBus on ESP32 uses a 3-step I2S cadence with a 33/66% duty cycle, which saves around 25% on memory consumption compared with the 4-step cadence. However, this default may not work reliably with LEDs that have tighter timing requirements, such as the WS2816B. We plan to take care of this automatically in future, but for now `#define NPB_CONF_4STEP_CADENCE` before the header import will switch the I2S cadence back to the older 4-step 75/25% approach.

### The platform specific named:  
**"Neo\<insert platform\>\<insert hardware detail\>\<insert LED name\>Method"**  
In most cases the above basic named methods should be all the methods you need to use for all platforms.  In a few cases, there are alternative methods that are useful to use on some platforms.  Here are just a few examples...    
* Neo**Esp8266BitBang**Ws2812xMethod - ESP8266 platform, using BitBang to drive output, for the WS2812x model LEDs.
* Neo**Esp32Rmt6**Ws2812xMethod - ESP32 platform, using RMT peripheral on channel 6, for the WS2812x model LEDs.
* Neo**Nrf52xPwmN**Ws2812xMethod - NRF52x platform, using PWM peripheral with a run time selected channel, for the WS2812x model LEDs.

Currently supported platforms that have specific methods:  
* [Esp32 Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/ESP32-NeoMethods)
* [Esp8266 Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/ESP8266-NeoMethods)
* [Nano 33 BLE (NRF52840) Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/Nano-33-BLE-NeoMethods)
