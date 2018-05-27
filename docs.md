# docs

## hadware

* battery connection: VCC/positive side of connector labelled with +
* to start when only a battery is connected: press button next to connector for ca 1 second
* Program: connect programmer via 20-pin JTAG connector
* Programmer will register as USB mass storage, copy program binary here
* Press reset button on programmer after software update

## software

[software](https://os.mbed.com/users/lwehmeier/code/fiasco_max32630/)

Build: register for mbed online ide, press compile, download binary file

* periodic data acquisition, see sdlogger.c/h for task. Writes data to textfile on sd card every 6 seconds
* image capture: every 3 minutes, task: VC76xx.c/h
* data transmission: pwmTx.h/cpp (encoding) and main.cpp (retrieve data from queue)
* other data acquisition tasks: acquirei2cdata/, displayData/, gpsTask.h/cpp, acquireDHT/

## TODO

* try adjusting camera baud rate to reduce image corruption. See BufferedSerial/
* check if GPS is working, add parsing for glonass data?
* upload new firmware version to mainboard

