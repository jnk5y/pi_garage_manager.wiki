# Pi Garage Manager Wiring Diagrams
Go here to read how to setup your pi software - [Pi Garage Manager README](https://github.com/jnk5y/pi_garage_manager/blob/master/README.md)

Here is the pi pin out for the raspberry pi A rev 2

![raspberry pin outs](https://www.richlynch.com/wp-content/uploads/2013/07/RPi_GPIO_550px.png)

My code assumes you connect to your relay with pin 2 (5v), pin 6 (ground), and pin 26 (GPIO7) pins as seen in the image below.

![pi to relay diagram](http://driscocity.com/wp-content/uploads/2014/05/connectrelay1.jpg)

Connect the relay to the back of your garage door opener (usually the 2 left screws).

![relay wiring](http://www.driscocity.com/wp-content/uploads/2014/05/relaywires.jpg) 
![garage door opener](http://www.driscocity.com/wp-content/uploads/2014/05/opener.jpg)

Connect the the magnetic sensor wires to pin 9 (ground) and pin 15 (GPIO 22).

# Thanks to:
# [Driscocity's Idiots Guide to a Raspberry Pi Garage Door Opener](http://www.driscocity.com/idiots-guide-to-a-raspberry-pi-garage-door-opener/)

# [Rich Lynch - Pi Garage Alert](https://www.richlynch.com/2013/07/27/pi_garage_alert_1/)

# [Shane Rowley](https://github.com/smrowley)