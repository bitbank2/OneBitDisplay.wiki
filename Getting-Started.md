### A few tips for getting started with the OneBitDisplay library
One of the most frequently asked questions is - "Why isn't there a true print function included in the library?" Many display libraries include a print/printf/println function to mimic the features of the Arduino Serial library. The reason I didn't include it is because it goes against one of the goals of the library - small code size. By adding a formatted print function, it would necessarily add a dependency on printf() or I would need to write similar code. If you need to print formatted output of numbers, strings, etc, you can do it like this:

`char szTemp[32];`<br>
`sprintf(szTemp, "My value = %d", myValue);`<br>
`obdWriteString(&obd, 0,0,0, szTemp, FONT_NORMAL, 0 1);`<br>

The printf() functions in the C runtime library are pretty large and I didn't want them to be a forced dependency within OneBitDisplay.
 
### What do the render flag and "back buffer" mean?
Microcontrollers often have meager resources available (RAM/ROM) and one of the goals of OneBitDisplay is to minimize the size of the code, font data and RAM usage. The majority of serial (I2C/SPI) displays are write-only; this means that we can't read back the data after it's written. For some operations (e.g. drawing lines) the new pixels need to be combined with the existing pixels on the display. If we're unable to read the display memory, how can we combine new and old pixels? The answer is to create a "back buffer" which has a copy of the display memory in our local memory. A 128x64 1 bit per pixel display needs (128x64)/8 = 1024 bytes. On the simplest of MCUs (ATtiny series), they usually have less than that amount of RAM. This means that we can't keep a copy of the display in memory and are limited to write-only operations such as drawing text which overwrites the background pixels. On 'larger' MCUs like the ARM Cortex-M, ESP32 and newer AVRs, there is enough RAM to keep a copy of the back buffer. This brings us back to the render flag. On systems which support a back buffer, it can be a speed advantage to prepare your drawing in memory, then write it to the display at a later time. The OneBitDisplay functions support this option through the render flag. Setting the render flag to true (1) tells the library to transmit the data immediately to the display (and keep a copy in memory if there is a back buffer). If you do operations with the render flag set to false (0), they'll only occur on the back buffer and when you're ready to display it, call the obdDumpBuffer() function.

### So Many Parameters! - What's the simplest way to get it working?
The simplest displays to connect use I2C since they only require 2 wires for communication (clock and data). There are still a number of options that need to be specified to get started. Here's the I2C initialization function:

**int obdI2CInit(OBDISP *pOBD, int iType, int iAddr, int bFlip, int bInvert, int bWire, int sda, int scl, int reset, int32_t iSpeed)**<br>
**pOBD** - Pointer to a OBDISP structure. This holds the unique info for your display. The OneBitDisplay library can manage any number of displays simultaneously, so your MCU can control one or more at a time.<br>
**iType** - The display type defined in OneBitDisplay.h. For I2C, this can be one of the OLED_xxx defines (e.g. OLED_128x64).<br>
**iAddr** - The I2C address of your display. Most OLEDs are at 0x3C or 0x3D. You can also set this to -1 and it will automatically detect the address of your display (if there is only 1 on the I2C bus).<br>
**bFlip** - A boolean indicating where the display is in the normal orientation (0) or flipped 180 degrees (1).<br>

