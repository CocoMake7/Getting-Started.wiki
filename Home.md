Welcome to the Getting-Started wiki!

![](https://raw.githubusercontent.com/CocoMake7/Getting-Started/master/photos/graphics/CocoMakeBeach85.png)

so let's get started!

# Getting-Started (for normal people)

Copy this into your arduino Preferences -> Additional Board Manager URLs https://cocomake7.github.io/CocoMake7/package_cocomake7_index.json

# CocoMake7 USBasp Driver for windows

1. Download [USBasp-win-driver-x86-x64-v3-2.zip](https://github.com/CocoMake7/Getting-Started/files/426289/USBasp-win-driver-x86-x64-v3-2.zip)
2. Then extract and run InstallDriver.exe
3. Restart computer
4. Replug CocoMake7 board

# Common Issues
It can happen during downloading the board info's and bad internet connection to get an errer "CRC not match"
Delete the boards through your file-browser. to find the location look in Arduino IDE -> preferences. Go into folder staging -> packages. And delete the cocomake7 boards. Restart Arduino and try to install again. 

## (for co-developers)
To install the full teeny (formerly known as BabyGnusbuino) board check our developer repository: https://github.com/TeenyRiot

Add this url to your board manager https://teenyriot.github.io/TeenyRiot/package_teenyriot_index.json

# The Circuit Schematic

![MrBaladuino ONE Schematic](https://raw.githubusercontent.com/CocoMake7/Getting-Started/master/photos/PCB-Masks%20and%20Schematics/MrBaladuinoONE_Schematic.png)

# The Bootloader

CocoMake7 is based on a bootloaed to turn it into a virtual USB device. The code is originally adapted from [V-USB](https://www.obdev.at/products/vusb/index.html) and later modified for the [babygnusbuino by a.n.y.m.a.](http://wiki.sgmk-ssam.ch/wiki/Babygnusbuino-v2).

## Installing the Bootloader

# Attaching a Coconut

# Making Boards

![CocoAttadu](https://raw.githubusercontent.com/CocoMake7/Getting-Started/master/photos/boards_variants/CocoAttadu.png)

There are many ways to [make this board](https://github.com/CocoMake7/Getting-Started/wiki/Make-Your-Own-Boards)! Just start soldering on a proto-board or design/etch your own circuits.
We made some PCB designs for manufacturing and smd soldering, aswell as simple one-sided boards to make in the Majority of the world locally. Check the [repository of the PCBs](https://github.com/CocoMake7/PCB-designs_Schematics) to download the pdfs.

![Evolution of the Coconut](https://raw.githubusercontent.com/CocoMake7/Getting-Started/master/photos/boards_variants/Evolution_of_coconuts.jpg)
