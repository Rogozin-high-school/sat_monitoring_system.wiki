This page documents the satellite computer.

## Hardware
The satellite computer is a raspberry pi zero w. We chose it because of the following reasons :
* __Cheap__ - It is very cheap and we can afford some spare ones is something goes bad.
* __Small__ - A nano satellite is small and there is no room to spare so our parts need to be as small as possible.
* __Wifi__ - Most of our communications is based on wifi so our computer has to come with wifi builtin.
* __Well Documented__ - The raspberry pi zero w is a very well known computer so a lot of documentation is available online to make our lives a bit easier.
* __Linux based__ - Most of the operating systems written for the raspberry pi zero w are linux based. Linux is the most popular operating system among server and mission critical systems and therefore it's very light weight, doesn't use much resources and stable.

## OS
The pi is running raspbian (preferably the lite version). Raspbian is a linux distribution.
Most of our system interaction is done using the command line and SSH (see SSH section for further info) so mastering the command line is a must.

## Wifi Connections
The pi is configured to first of all connect to the lab's stationary multipurpose wifi network that all of the devices in the lab are connected to.  
It's second priority is a wifi network created by a NodeMCU esp8266. It's purpose is to let us remotely control the pi (further expalanation in the SSH section). The wifi network can be generated but any other wifi enabled device but we currently use the NodeMCU because it is very cheap, requires only 5V so we can power it very easily, and is very light and portable so we can use it everywhere we can power it.

## SSH
SSH stands for Secure Shell, which means it lets you open a shell (often called a terminal) of another computer securely and over the internet. It comes by default with most linux distribution (raspbian included). It is very useful for controlling system without monitors and any input devices connected but are connected to the internet, like servers.  

The pi is configured to have ssh enabled, we tried enabling SSH over USB using this guide ([link](https://gist.github.com/gbaman/975e2db164b3ca2b51ae11e45e8fd40a#file-howtootgfast-md)) but we encoutered some problems and we think the current solution (the pi automatically connecting to a wifi network) is better.  
In raspbian it can be enabled with the setting or using the command ```sudo raspi-config``` and enable it in the interfacing section.

## I2C
Some of our sensor and hardware use I2C to communicate with the pi so it has to be enabled.  
In raspbian it can be enabled with the setting or using the command ```sudo raspi-config``` and enable it in the interfacing section.

## Debian Packages
The following debian packages are installed on the pi :
* __vsftpd__ - Allows for file transfer from and to the pi.
* __i2c-tools__ - A very useful package when handling i2c devices and contains various useful tools, such as ```i2cdetect```.
* __python3__ - Python is a popular programming language and our software is written using python3, it should come pre installed with most linux distributions (including raspbian).
* __python3-smbus__ - Python software for reading and writing to i2c devices, essential for communicating with i2c devices using python.
* __python3-numpy__ - A very useful python library for handling math and vectors.
