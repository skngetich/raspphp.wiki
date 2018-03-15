# This project turns on/off led using a Raspberry Pi web server
## **Getting Started**
The first thing is to wire up the LED to the Raspberry Pi.
![LED connection to the Raspberry Pi](https://github.com/kongSteve/raspphp/blob/master/Pi-LED.png)
* Connect the LED to **GPIO pin 18**
*along with a 330ohm resistor to GND
That is the LED we are controlling with php web server
***
## Prerequisite
Lets first update the raspberryPi system. In the terminal run:
> **`sudo apt update`**

>** `sudo apt upgrade`**

In order for php to turn on/off the LED we need to have the following packages installed:

**1. Apache**
To install apache in the terminal run:

>**`sudo apt install apache2`**

To check if apache is installed run the command:

>`apache2 help`


**2. php**

**1. Apache**

