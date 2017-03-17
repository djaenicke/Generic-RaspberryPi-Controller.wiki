Welcome to the Generic-RaspberryPi-Controller wiki!

# About the Project
I had some interest in learning the basics of web pages, middleware, and databases, but needed a way to learn it. This project allowed me to bridge my expertise (electrical engineering) with the new topics.

## Overview
The basic idea was to allow a user to configure the Raspberry Pi's general purpose input/outputs (GPIO) and monitor/control them in real-time with a web interface.

## How it Works
There is a MySQL database called PiControllerInfo containing a table called GPIO on the Raspberry Pi. This table saves the configuration and current state of each GPIO through the following fields: 
*id
*name
*isOutput
*isHigh
*isDisplayed
*isPulled
*pullType


