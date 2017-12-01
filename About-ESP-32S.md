# Procedure for setup prepartion

## Install ESP firmware from Raspberry-PI

* sudo apt-get update && sudo apt-get upgrade
* sudo pip3 install esptool
* dmesg | grep ttyUSB
* esptool.py --port /dev/ttyUSB0 flash_id
* esptool.py --port /dev/ttyUSB0 erase_flash
* esptool.py --port /dev/ttyUSB0 write_flash 0x1000 <path: esp32-20171128-v1.9.2-444-g292816a1.bin>
* http://micropython.org/download#esp32 to get the daily ready bin

## Go into REPL
root@octopi:/home/p> i# **rshell --buffer-size=30 -p /dev/ttyUSB0**
> 
> Connecting to /dev/ttyUSB0 ...
> Welcome to rshell. Use Control-D to exit.
> 

/home/pi> **boards**
> pyboard @ /dev/ttyUSB0 connected Dirs: /boot.py /pyboard/boot.py
> 

/home/pi> **repl**
> Entering REPL. Use Control-X to exit.
> >
> MicroPython v1.9.2-444-g292816a1 on 2017-11-28; ESP32 module with ESP32
> Type "help()" for more information.
> 

## install picoweb
* import upip
* upip.install('picoweb')

## Upload file
* sudo apt-get install python-pip
* pip install adafruit-ampy （sometimes not work which saying no package, but actually its a network problem)
* ampy --port /dev/ttyUSB0 run/put/get/rm/ls [script name]

## Helpful page
ESP-32:
   * https://techtutorialsx.com/2017/09/01/esp32-micropython-http-webserver-with-picoweb/
   * https://www.rototron.info/raspberry-pi-esp32-micropython-tutorial/
   * http://docs.micropython.org/en/latest/esp8266/esp8266/tutorial/repl.html
   * http://micropython.org/download#esp8266
   * https://github.com/dhylands/rshell
   * https://github.com/micropython/webrepl
   * http://micropython.org/webrepl/

Regex:
   * http://rubular.com/r/u1k4Mkqbvp
   * https://docs.python.org/3/howto/regex.html
