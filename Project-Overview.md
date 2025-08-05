# Overview

This is a final project of coursera.org specialization [Advanced Embedded Linux Development Specialization](https://www.coursera.org/specializations/advanced-embedded-linux-development). 

The goal of the current project is to create an application to measure vehicle acceleration using Raspberry Pi connected to a GNSS module. 
Here is the simple diagram showing all hardware components of the system:

<p align="center">
<img width="786" height="371" alt="final_prj_hw_overview" src="https://github.com/user-attachments/assets/343f79c5-9a82-4fee-b49b-5879463db0e3" />
</p>



Simple workflow can be described as follows:
* Acceleration measurement start is initiated using Telegram bot running on iPhone
* Telegram Bot Server application running on RPi catches start signal and sends it to the socket using `nc`
* Socket application retrieves start signal and passes it to GNSS driver
* GNSS driver tests connection to satellites and returns status
* GNSS driver interprets location from GNSS module and converts it to speed in km/h
* Socket application interprets speed and/or status messages and sends out acceleration data to socket
* Telegram Bot Server application gets data from socket and sends report to Telegram Bot

# Target Build System
Build system is Yocto Project.

# Hardware Platform
Hardware platform used is Raspberry Pi 4 model B with Ublox NEO-8M GNSS module connected to it via UART. GNSS Module is soldered to a motherboard ordered from ALiExpress.

# Open Source Projects Used
TBD

# Previously Discussed Content
The project will partially use `aesdsocket` application. Parts that will not change from existing implementation:
* Basic application initialization
* Establishing socket connections
* Send/receive data to/from Linux kernel character device

GNSS module driver will communicate to user space as a character device. Read/write functions will be partially inherited from `aesdchar` kernel module.
Also, yocto project will be adapted to be used with Raspberry Pi 4 but otherwise will mostly stay the same


# New Content
`aesdsocket` will only work with GNSS driver kernel module. It will be modified to accept two commands `start` and `stop` and pass them to GNSS module driver. It will also interpret timestamped speed values returned from GNSS driver, handle failures and timeouts, calculate acceleration and return a report.

GNSS module driver will be called `gnssaccel`. Here's list of its functions:
* TBD

TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
This project will be done only by myself.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
N/A

# Team project members:
JustOxy666 - Developer

# Schedule Page
TBD: Include link to shared schedule wiki page below.