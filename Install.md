# Installation
How to install the RasPipBoy onto your Rasperry Pi.

I'll assume you're starting with a freshly-created SD-card.

These steps *should* work with the standard [Raspbian](http://www.raspberrypi.org/downloads) distribution.

I've been developing using the Adafruit [Occidentalis](http://learn.adafruit.com/adafruit-raspberry-pi-educational-linux-distro/overview) distro (I wanted to be sure their [WebIDE](http://learn.adafruit.com/webide/) would work right), and am typing some of this from memory, so some of these steps may need fixing...

* Update distro:
    * **sudo apt-get update**
    * **sudo apt-get dist-upgrade**
* Set up expected screen size to 640x480: (with overscan fitted to an [Adafruit 3.5" composite-input TFT](http://www.adafruit.com/products/913))
    * Edit the config file:
        * **sudo nano /boot/config.txt**
    * Edit/uncomment the relevant lines:
        * **framebuffer_width=640**
        * **framebuffer_height=480**
        * **disable_overscan=1**
        * **overscan_left=36**
        * **overscan_right=18**   
        * **overscan_top=0**
        * **overscan_bottom=0**  
        * **sdtv_mode=2**
            * I know this is an odd combination of overscan/disabled, but that's what allowed me to fill the whole of the TFT.
    * **Ctrl-X** to quit/save 
* Get main requirements:
    * **sudo apt-get install avahi-daemon git python python-pygame python-imaging python-pip**
* Get Git:
    * **sudo apt-get install git**
* Make folder for project, and download latest version from Bitbucket:
    * **mkdir raspipboy; cd raspipboy**
    * **git clone git@bitbucket.org:selectnone/raspipboy.git**
* *(optional)* To use GPS:
    * I'm using a [Skylab SKM53 UART GPS module](http://www.ebay.co.uk/itm/Skylab-UART-Serial-GPS-Module-For-Arduino-uController-with-Breakout-Board-Pins-/321104992692), which is connected to my RasPi's GPIO port.
    * Get GPSD and the GPS Python library: 
        * **sudo apt-get install gpsd gpsd-clients python-gps**
    * Run GPSD configuration:
        * **sudo dpkg-reconfigure gpsd**
        * Set 'Device' to Pi's GPIO serial port:
            * **/dev/ttyAMA0**
* *(optional)* To use RasPi camera-module as V.A.T.S. camera:
    * Connect camera, and enable it in the config menu:
        * **sudo raspi-config**  
    * Download GPIO and [PiCamera](https://pypi.python.org/pypi/picamera) Python libraries:
        * **sudo apt-get install python-rpi.gpio**
        * **sudo easy_install -U picamera**
* *(optional)* Set up symbolic-link **/dev/teensy** for Teensy USB-serial port:
	* Create file:
		* **/etc/udev/rules.d/99-usb-serial.rules**
	* Add line to describe the Teensy and generate symlink:
		* **SUBSYSTEM=="tty", ATTRS{manufacturer}=="Teensyduino", SYMLINK+="teensy"**
* [Edit **config.py**](Config.md) to tweak Pip-Boy options 
* Run it!
    * **sudo python main.py**