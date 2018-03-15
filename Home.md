# This project turns on/off led using a Raspberry Pi web server

## **Getting Started**
The first thing is to wire up the LED to the Raspberry Pi.
![LED connection to the Raspberry Pi](https://github.com/kongSteve/raspphp/blob/master/Pi-LED.png)
* Connect the LED to **GPIO pin 18**
*along with a 330ohm resistor to GND
That is the LED we are controlling with php web server

next, clone this repository to the **/var/www/html/**. Run the following command.

>**`cd /var/www/html/`**

>**`sudo git clone `**

check to see if the folder has been cloned to **/var/www/html/** by running the following command:

>**`ls`**

you should see the folder **raspphp** .get into the folder by running the command below;

>**`cd raspphp`**

***
## Prerequisite
Lets first update the raspberryPi system. In the terminal run:
>**`sudo apt update`**

>**`sudo apt upgrade`**

In order for php to turn on/off the LED we need to have the following packages installed:

### 1. Apache
To install apache in the terminal run:

>**`sudo apt install apache2`**

To check if apache is installed run the command:

>**`apache2 help`**

### 2. php

First, check if php is installed.This is done by the running the command below:

>**`php --version`**

The above command shows you the version of php installed in your system.

If there is no output then you need to install php.This is done by running the command below.

>**`sudo apt install php`**  or

>**`sudo apt install php5`** 

### 3. wiringPi

This package helps to control the state of the LED.

In the **raspphp** folder get into a subfolder called **wiringPi**:

>**`cd wiringPi`**

once in the folder run the command below:

>**`./build`**

This will set up the package that you are going to use to control the state of the led light.

run the gpio command to check the installation:

>**`gpio -v`**

>**`gpio readall`**

Now let's run the gpio command to turn on the led command by running the following command:

>**`gpio -g mode 18 out`**  this sets the pin mode to OUTPUT

>**`gpio -g write 18 1`**   this turns on the LED light on

>**`gpio -g write 18 0`**  this turns on the LED light off

## Run the Web Server
Go to your web browser and put the address of the raspberry pi on the address bar

![](https://github.com/kongSteve/raspphp/blob/master/web.PNG)

![](https://github.com/kongSteve/raspphp/blob/master/web2.PNG)








