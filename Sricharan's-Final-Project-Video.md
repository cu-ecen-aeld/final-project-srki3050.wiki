# Overview

This page provides an overview of Sricharan Kidambi's contribution to the AESD Final Project - Battery Monitoring System.

# Video Outline

See [Video](https://drive.google.com/file/d/1poCwprO0c3M9udAkPBvIp0YneEjVWWS7/view?usp=share_link)

* Interfacing TMP100 sensor over I2C bus
* Client Programming to receive the server data.
* Posix Message Queue Debugging for thread safe time managed functionality.

# Challenges

Challenges to get the project completed were:
* Implementing I2C on raspberry PI
* Writing Buildroot Enabled Packages
* Enabling Socket based transmission buildroot.

# Lessons Learned

* How to build a buildroot on ARM architecture platform based Microncontrollers.
* Open source buildroot documentation on PiGPIO library, I2C detect.
* How POSIX message queues work and how to efficiently make your system timed. (Where to use cyclic loop and where to use timed processes).

