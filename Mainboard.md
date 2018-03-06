## Update

During the last Design Day we decided to use [mbed](https://os.mbed.com) on an MAX32630FTHR platform ([board info](http://www.farnell.com/datasheets/2236347.pdf?_ga=2.45479213.847554569.1520338928-293370892.1519122054), [on farnell/element14](http://uk.farnell.com/maxim-integrated-products/max32630fthr/pegasus-brd-wearable-medical-fitness/dp/2723406?st=max32630fthr)), as this allows using a RTOS (Threading, resilience against crashing tasks, simpler concurrency).

# Mainboard for FIASCO

Based on out current plans, the HAB's mainboard will have to process and transmit the following data:

* Acceleration
* Gyroscopic data
* Temperatures (We will have the main temp. sensor and built-in temperature sensors in the DHT11, BMP180 and MPU6050)
* (compressed) camera data for live view
* Rel. Humidity

The current transmitter should be able to transmit at up to 10KBit/s (please verify, I could not find a datasheet, only for the [NT**X**2B](http://www.radiometrix.com/content/ntx2b) which has a much lower range). Based on the block diagram in the [datasheet](http://www.radiometrix.com/files/additional/ntx2bnrx2b_0.pdf) there's no FIFO buffering th transmit data, thus we need to feed it a new bit every _100us_ to achieve the maximum data rate (if feasible, connection quality might be to bad at long distances for 10KBit/s). And as we're planning to transmit quite a lot of data we should try to get the data rate as high as possible.

The data transmission will require some kind of efficient encoding/framing as we will not only be sending text data (camera). Leon (@lwehmeier) is currently implementing and testing different framing methods.


**Why does all of this matter?**

The Arduinos _uno_ and _mega_ use Microchip (former Atmel) AVR 8-Bit microcontrollers running at 16MHz, with most instructions taking a single cycle, memory access instructions (LD, ST, etc.) 2 cycles. This means that, on average, we will have to do most of our encoding and transmission in 1600 CPU cycles (which is not much on an 8-Bit architecture, every integer operation with a range >255 will need several operations on its 8-bit fragments). This already assumes that we do not transmit during data acquisition.
_Note:_ We could potentially use the AVR's buffered SPI for data transmission, allowing us to send chunks of 8 bit to the transmitter.

In addition, the AVRs are quite limited in terms of RAM and ROM, which might become problematic depending on the amount of sensors and libraries.


**Solutions?**

We should consider
* using multiple AVRs for the tasks, e.g. one for data storage, one for transmission, one for acquisition
* using a more powerful platform, e.g. an ARM based Arduino Due or Zero
* using a non-Arduino platform, pref. ARM Cortex based (energy consumption, easy to program, cheap)
  - Would allow using an RTOS and simplify merging our many different programs for sensors and logging as each one could be run as (independent) process/thread
  - There are many
  - STM32 Nucleo F767ZI 200MHZ 32-Bit ARM CPU, 512K SRAM, 2M Flash; ca. 25L
  - MAX32630FTHR 100MHZ ARM, 512K RAM, 2M Flash, onboard accelerometer and gyro for additional data, onboard SD-Card slot and hardware support, includes Bluetooth (connecting to our phone?) (Board works quite well and is easy to use, that's the board I used for getting our sensors up and running); 25$ and quite a lot smaller than our Arduinos (Arduino nano sized)