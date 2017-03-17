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

### The Middleware\API and AJAX...
Now for the middleware. The middleware is written in PHP, and its job is to respond to the AJAX HTTP requests being made by the client. 

### The Front End
The web pages themselves are a combination of PHP, HTML, CSS, and JavaScript. PHP was used on the client side to build a pseudo table containing the GPIO's information. I'd like to note that this could have also been done in JavaScript. The JavaScript monitors the user input fields in the HTML and makes AJAX HTTP requests to the middleware on any change. The JS also makes queries to the middleware every 1 second in order to get the GPIOs current states. This is done to provide the real-time feedback of the GPIOs that are configured as inputs.


