Welcome to the Generic-RaspberryPi-Controller wiki!

# About the Project
I had some interest in learning the basics of web pages, middleware, and databases, but needed a way to learn it. This project allowed me to bridge my expertise (electrical engineering) with the new topics.

## Overview
The basic idea was to allow a user to configure the Raspberry Pi's general purpose input/outputs (GPIO) and monitor/control them in real-time with a web interface.

## How it Works
### The Database...
There is a MySQL database called PiControllerInfo containing a table called GPIO on the Raspberry Pi. This table saves the configuration and current state of each GPIO through the following fields: 
* id - corresponds to the actual pin number
* name - a configurable alias for each GPIO
* isOutput - either 0 or 1 with 0 making the GPIO an input and 1 making the GPIO an output
* isHigh - either 0 or 1 with 0 indicating the GPIO is at 0V (Low) or 1 indicating the GPIO is at 3.3V (High)
* isDisplayed - either 0 or 1 with 0 making the GPIO's information hidden in the web page and 1 displaying the information
* isPulled - either 0 or 1 with 0 making the GPIO "float" and 1 making the GPIO be either pulled up or pulled down
* pullType - either "Down" or "Up"; determines which internal resistor is used to keep the GPIO from floating

### The Python Script...
The database is accessed by both the middleware and a custom Python script. While the middleware is pretty straightforward, the Python script is a bit more tricky. The Python script is the software layer between the database and the "metal". Its job is to constantly update the GPIOs based on the configurations in the database and report the current state of the GPIOs back to the database.

### The Middleware\API and the AJAX...
Now for the middleware... The middleware is written in PHP, and its job is to accept and send data to the client. The JavaScript running on the users browser uses AJAX HTTP GET requests to update configuration values and query the "isHigh" field from the database.


