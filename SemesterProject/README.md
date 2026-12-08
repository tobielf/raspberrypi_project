# Smarthomed

---

## Hardware Connection

**Using WiringPi number**

### LED pins

Pin 7, 0, 2, 3, 25.

### SPI pins

MOSI MISO SCLK 3V3

SPI Module: 

MCP3208 - 8Channel Analog Digital Converter.

### I2C pins

SDA SCL

I2C Module: 

BMP180 - Temperature and Pressure Sensor.

LCD1602 - 2 Line 16 Characters LCD Display.

### L293D pins

Pin 21(LEFT), 22(RIGHT), 23(ENABLE)

### Button pins

Pin 6(UP), 5(DOWN), 26(LEFT), 4(RIGHT)

### Alarm Light

Pin 24

### Mercury Switcher

Pin 27

### DHT11

Pin 28

### Motion Detector

Pin 29

## Software Setting

0. Dependencies.
   This software relies on two libraries to function correctly. It uses [wiringPi](https://github.com/wiringpi/wiringpi) to manipulate devices connected to the GPIO/SPI/I2C. The library runs in userspace and uses a coarse clock, so some devices that require an accurate clock for communication may not work. Future work plans to implement device drivers in kernel space to achieve precise clocking. Please refer to the wiringPi GitHub page to install the library. This software also uses [libevent](https://libevent.org) to build a simple HTTP server and handle other asynchronous events. The following command installs the libevent library.

   ```
   sudo apt install libevent-dev
   ```

1. How to build.
   The `make` command will take care of everything.
   Just go to the folder "src" and type: `make`

2. How to run.
   Run: `sudo ./bin/smarthomed`
   It will start a web server listening on `<yourIP>:80`. And you can interact with the screen display to check the value.

3. Send your Siri or Google Assistant request to the following URL, and it will give you the response.

> "LED ON": GET "http://`<Your IP>`/switch/on?led=`<LED Number>`",
>
> Response: 200 OK
>
> "LED OFF": GET "http://`<Your IP>`/switch/off?led=`<LED Number>`",
>
> Response: 200 OK
>
> "LED STATUS": GET "http://`<Your IP>`/status?led=`<LED Number>`",
>
> Response: 200 OK, data: `0` off, `1` on.
>
> "BMP180": GET "http://`<Your IP>`/temp/status",
>
> Response: 200 OK, data: `{"temperature": 24.5, "humidity": 0%}`
>
> "DHT11": GET "http://`<Your IP>`/temp_humi/status"
>
> Response: 200 OK, data: `{"temperature": 21.5, "humidity": 30%}`

4. How to reuse this module.
   This project comes with the "Doxyfile", which allows 
   you to generate documentation using Doxygen.
   With the help of this document, you will know how 
   to use this module. So, you can reuse the code elsewhere.
   See more about Doxygen on: 
   <http://www.stack.nl/~dimitri/doxygen/>

5. Demo Video

    ToDo

6. How to contact.
   email:<Xiangyu.Guo@asu.edu>