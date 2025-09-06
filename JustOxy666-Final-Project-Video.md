# Overview
This page provides an overview of JustOxy666 contribution to the AESD Final Project - Acceleration Meter.

This project was implemented by a single person, not a group.

# Video Outline
See [Acceleration Meter - Coursera Project - Final Video](https://youtu.be/4ZUXAsjiqPM)

The video demonstrates:
* Powering up of Raspberry Pi 4B using power bank
* uBlox Neo 6M GNSS module attached to RPi's UART port
* Brief description of applications running inside RPi
* Communication with `aesd-tgbot-server` using Telegram Bot
* Acceleration report received in Telegram

# Challenges
My most difficult challenge when implementing this project were:
* Configuring Yocto to build a custom image with functionality necessary for specific needs e.g. enabling UART3 that is disabled by default or finding and enabling specific packages inside layers
* Setting up Yocto for running .NET applications on ARM
   * Finding correct layer that contains all necessary functionality (`meta-mono`)
   * Setting up custom recipe to build `aesd-tgbot-server` with all dependencies
* Setting up TTY Line Discipline to capture data from TTY device, parse it and correctly pass to user space (there is a little information about this on the Internet)
* Setting up GNSS module, finding correct way to send UBX messages to disable some NMEA messages output and change module baud rate
* Setting up pthreads and state machine in `aesd-gnssposget-server` to parse data and not lose it while handling user requests from socket.

# Lessons Learned
The most important topics I learned from this project were:
* TTY Line Disciplines allow pretty easy handling of TTY devices (after you understand how to use it)
* There is a very handy default circular buffer in linux kernel - `kfifo`
* There is a maximum chunk size that kernel module can provide to user space in one read - 64 (can be changed but then kernel has to be patched)
* Everything about Yocto, a lot of different little things that are hard to realize when you are not familiar with it
* Handling strings in C is pretty painful. E.g. there are several ways to split char buffer using separator and the most popular way found online is not the best one. A lot of experience of working with char buffers obtained in general
* Amount of working time needed for this project turned out to be about twice the time I expected
* Even if you get GNSS fix indoors once, you are not guaranteed to obtain in later. A common square external antenna that comes with GNSS modules bought from some Chinese marketplaces is not suitable for indoor use
* Think twice and make sure you are connecting GNSS module to correct pins. One module of mine was burned :(