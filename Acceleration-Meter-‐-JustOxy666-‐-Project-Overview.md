# Overview

This is a final project of coursera.org specialization [Advanced Embedded Linux Development Specialization](https://www.coursera.org/specializations/advanced-embedded-linux-development). 

The goal of the current project is to create an application to measure vehicle acceleration using Raspberry Pi connected to a GNSS module. 
Here is the simple diagram showing all hardware components of the system:

<p align="center">
<img width="786" height="371" alt="final_prj_hw_overview" src="https://github.com/user-attachments/assets/fdb1e4b0-a44a-4451-99c4-6ce57443ecf9" />
</p>

Simple workflow can be described as follows:
* Acceleration measurement start is initiated using Telegram bot running on iPhone
* Telegram Bot Server application running `aesd-tgbot-server` on RPi catches start signal and sends it to `aesds-gnssposget-server` via socket
* Socket application retrieves start signal and passes it to GNSS driver
* GNSS driver tests connection to satellites and returns status
* GNSS driver interprets location from GNSS module and passes coordinates back to user space, to `aesds-gnssposget-server` app
* Socket application calculates speed, acceleration sends out acceleration data report to socket
* Telegram Bot Server application `aesd-tgbot-server` gets data from socket and sends report to Telegram Bot

# Target Build System
Build system is Yocto Project.

# Hardware Platform
Hardware platform used is Raspberry Pi 4 model B with Ublox NEO-6M GNSS module EVB. They are connected via UART. 

# Open Source Projects Used
Telegram Bot API library for .NET [WTelegramBot](https://github.com/wiz0u/WTelegramBot/tree/master)

# Previously Discussed Content
The project will partially use `aesdsocket` application. Parts that will not change from existing implementation:
* Basic application initialization
* Establishing socket connections
* Send/receive data to/from custom GNSS module driver running in Linux kernel space

GNSS module driver will communicate to user space via `ioctl`. Some functions will be partially inherited from `aesdchar` kernel module.
Also, yocto environment will be adapted to be used with Raspberry Pi 4 but otherwise will mostly stay the same

# New Content
`aesdsocket` will be called `aesd-gnssposget-server` and will only work with GNSS module kernel driver. List of new functionality:
* Accept commands `start`, `abort` and `get_status` from socket
* On command `get_status` retrieve GNSS signal status from `aesd-gnssposget-driver` and send back to socket
* On command `start` - run thread which continuously gets GNSS speed from `aesd-gnssposget-driver`, analyze it and send acceleration data report back to socket
* Handle errors, timeouts etc when running `start` command
* On command `abort`, stop actions started with `start` and disconnect from TTY Line Discipline

GNSS module driver will be called `aesd-gnssposget-driver`. Here's list of its functions:
* Initialize TTY line discipline to wrap communication with Ublox NEO 6M GNSS module 
* Receive NMEA strings from GNSS module via UART
* Pass GNSS signal status back to user space
* Pass GNSS coordinates and speed back to user space

Telegram bot server application written in C# functionality:
* Connect to Telegram bot using official API
* Poll for messages from client
* Poll for messages from `aesd-gnssposget-server`
* Pass received messages to `aesd-gnssposget-server`
* Run state machine to communicate with `aesd-gnssposget-server` using commands
* Pass received messages back to client

.NET included in Yocto (meta-mono layer)

`aesd-connman-connect`:
* Scripts that will establish WiFi connection using `connmanctl` automatically on boot using predefined WiFi SSID and password
* Script files will be locally stored inside `meta-aesd` layer in Yocto repository

# Shared Material
This project will be done only by myself.

# Source Code Organization
* Yocto Repository will be hosted at https://github.com/JustOxy666/final-project-assignment-justoxy666
* `aesd-gnssposget-server` application and `aesd-gnssposget-driver` driver code will be hosted in a repository at https://github.com/JustOxy666/aesd-finalprj-linuxapps
* Telegram Bot host application `aesd-tgbot-server` will be hosted in a repository at https://github.com/JustOxy666/aesd-finalprj-tgbotserver

# Group Overview
Project has only one member - JustOxy666

# Team project members:
JustOxy666 - Developer

# Schedule Page
https://github.com/cu-ecen-aeld/final-project-JustOxy666/wiki/Final-Project-Assignment-Schedule

# GitHub project link
[AESD Final Project - Acceleration Meter - JustOxy666](https://github.com/users/JustOxy666/projects/5)

# Student Video Demos
[Final Project Video page](https://github.com/cu-ecen-aeld/final-project-JustOxy666/wiki/Acceleration-Meter-%E2%80%90-JustOxy666-%E2%80%90-Final-Project-Video)