There is a large selection of DotStar (two wire) Methods to pick from.  They generally should only be used with DotStar Features.  The names of them come in several varieties: The bit bang, hardware SPI, hardware SPI with a specific speed, and the platform specific named. 

### The BitBang named:  
**"\<insert LED name\>Method"**  
Simply insert the model name of your LED before "Method" and more than likely you will find a method that works for you.  
* **DotStar**Method - (generic DotStar, APA 102) The most compatible and if yours isn't listed below a good first selection.  
* **Ws2801**Method - (WS2801) 
* **Tlc5947**Method - (TLC5947)
* **P9813**Method - (P9813) Must use the P9813BgrFeature.
* **Lpd8806**Method - (LPD8806) Must use either Lpd8806BrgFeature or Lpd8806GrbFeature color feature.  
* **Lpd6803**Method - (LPD6803) Must use one of the many Lpd6803*Feature.  
* **Sm16716**Method - (SM16716) Use the DotStarRgbFeature color feature.  Only supported as BitBang.  
* **Mbi6033**Method - (MBI6033) Must use 16 bit per color element color feature like NeoGrb48Feature. Only supported as BitBang.  NOTE that due to the unique protocol, the first pixel is at the other end of the strip from where the signal wire attaches.  This is unique to these MBI6033.

Provide the Pins to use for Data and Clock by setting them in the constructor:   
`NeoPixelBus(uint16_t countPixels, uint8_t pinClock, uint8_t pinData)`.  

### Hardware SPI named:  
**"\<insert LED name\>SpiMethod"**  
Simply insert the model name of your LED before "SpiMethod".  It will use the available hardware SPI support for the board you build with.  
* **DotStarSpi**Method - (generic DotStar, APA 102) The most compatible and if yours isn't listed below a good first selection.  
* **Ws2801Spi**Method - (WS2801) 
* **Tlc5947Spi**Method - (TLC5947)
* **P9813Spi**Method - (P9813) Must use the P9813BgrFeature.
* **Lpd8806Spi**Method - (LPD8806) Must use either Lpd8806BrgFeature or Lpd8806GrbFeature color feature.  
* **Lpd6803Spi**Method - (LPD6803) Must use one of the many Lpd6803*Feature.  

Generally, the clock and data pins are not changeable for hardware support and thus the Pins argument is omitted on the constructor.  If the pins are changeable like on the ESP32, then provide the pins to `strip.Begin(int8_t sck, int8_t miso, int8_t mosi, int8_t ss)`.  
NOTE: The hardware pins on the board are often labeled as MOSI for data, and MSCLK or CLK for the clock.  
NOTE: The SPI clock speed will be 10MHz.

### Hardware SPI with specific speed named:  
**"\<insert LED name\>Spi\<speed\>Method"**  
Simply insert the model name of your LED before "Spi", add a speed designator, and then append with "Method".  It will use the available hardware SPI support for the board you build with.  
The optional speed designator can be any of the following:  
* 40Mhz - very high speed, not all LEDs support this.
* 20Mhz - high speed, most LEDs support this but requires extra care be taken with the wires for good signal without noise.
* 30Mhz - only used with TLC5947. the default for standalone LEDs.  
* 10Mhz - the default speed
* 15Mhz - only used with TLC5947. the default for cascaded LEDs.  
* 5Mhz - slower speed good for more noisy signal wires
* 2Mhz - slow speed good for poor wiring
* 1Mhz - slow speed good for poor wiring 
* 500Kh - slow speed good for poor wiring 
* Hz - exposes the ability to set the speed at run-time.  See `strip.SetMethodSettings()` and `NeoSpiSettings`.

A few examples would be:
* DotStar**Spi40Mhz**Method - generic DotStar running on hardware SPI at 40Mhz.  
* Ws2801**Spi2Mhz**Method - WS2801 running on hardware SPI at 2Mhz.   
* Tlc5947**Spi15Mhz**Method - TLC5947 running at its low normal of 15Mhz.  
* P9813**SpiHz**Method - P9813 running on hardware SPI with the speed set at run-time by latter calling `strip.SetMethodSettings()`.  
 
Generally, the clock and data pins are not changeable for hardware support and thus the Pins argument is omitted on the constructor.  If the pins are changeable like on the ESP32, then provide the pins to `strip.Begin(int8_t sck, int8_t miso, int8_t mosi, int8_t ss)`.  
NOTE: The hardware pins on the board are often labeled as MOSI for data, and MSCLK or CLK for the clock.  

### The platform specific named:  
**"\<insert LED name\>\<insert hardware detail\>\<insert option speed\>Method"**  
In most cases the above basic named methods should be all the methods you need to use for all platforms.  In a few cases, there are alternative methods that are useful to use on some platforms.  Here are just a few examples...    
* DotStar**Esp32Vspi**Method - ESP32 platform, using hardware VSPI to drive output, for the generic DotStar.
* DotStar**Esp32Hspi2Mhz**Method - ESP32 platform, using hardware HSPI to drive output, at 2Mhz speed, for the generic DotStar.
* DotStar**Esp32DmaSpi**Method - ESP32 platform, using hardware DMA SPI to asynchronously drive output, for the generic DotStar.

Currently supported platforms that have specific methods:  
* [Esp32 Platform specific methods](https://github.com/Makuna/NeoPixelBus/wiki/ESP32-DotStar-Methods)

