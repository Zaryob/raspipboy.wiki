# RasPipBoy

It's the [Pip-Boy 3000 user interface](http://www.youtube.com/watch?v=2iHNDYLm9-A&list=PLickeZlNSDh1gQIhxbzHKZVxq465AhWfz&index=1), written in Python for the [Raspberry Pi](http://www.raspberrypi.org/)! 

I've also included [Arduino](http://arduino.cc/) code for a custom [Teensy 2++](http://www.pjrc.com/teensy/) USB-serial controller - this project can also be controlled via a standard keyboard.

Apologies about any messy code - this was my first Python project!

## Thanks and asset-sources:
* This project was developed using the [Adafruit WebIDE](http://learn.adafruit.com/webide/), which I've found to be invaluable for working directly on the Pi.
* Thanks to [R Grieve](https://bitbucket.org/grieve) for his [PypBoy](https://github.com/grieve/pypboy) which served as inspiration and an early template for this project - I started out attempting to bugfix and extend that before deciding to start this project from scratch :)
* Many thanks to [Bethesda](http://bethsoft.com/en-gb) for developing the excellent [*Fallout 3*](http://fallout.wikia.com/wiki/Fallout_3), the game the [Pip-Boy 3000](http://fallout.wikia.com/wiki/Pip-Boy_3000) originally comes from.  I've used various textures and sounds from the game (I'm *hoping* they'll turn a blind eye to my distributing those, if they notice!)
* I've included a chunk of a script from the [GDAL library](http://www.gdal.org/) (gdal2tiles.py) that I'm using to convert between pixels/meters/latitudelongitude coordinates.  I found this bit on a page somewhere, and it did the job; I don't know if there's a full working GDAL library for the RasPi, so I've just kept it instead of listing that as a requirement.
* Thanks to [D Jones](https://github.com/waveform80) for his [PiCamera](https://pypi.python.org/pypi/picamera) library, and for [helping me](http://www.raspberrypi.org/phpBB3/viewtopic.php?f=43&t=56478) get it to work.
* This project uses the [Monofonto](http://www.dafont.com/monofonto.font) font to display text, matching the font used by the 'original' Pip-Boy.  It also uses a custom version with tweaked kerning that I made to better match the in-game graphics.
* The splash-screen jingle is [tada.wav](http://www.youtube.com/watch?v=G7YiwTpQdT8) sculpted into an approximation of the [*Fallout 3* opening theme](http://www.youtube.com/watch?v=Hl5xbFXrFU4#t=13) :D

## Options

Various interface options can be set by editing **config.py**.
These will be automatically set to False if the related hardware/libraries are missing, so this *should* work with the default settings.

### FLAGS
#### USE_INTERNET
Local maps for the current position, and the locations of some nearby places, will be automatically downloaded from Google on startup.
This data is cached, so won't be download this every time if the position stays the same.
The app *must* be run at least once with the internet connected, in order to download this data - once it has this cached data, it won't need to be connected to the internet again.

#### USE_GPS
Use GPS module, accessed via GPSD daemon.
This is used by map-modes to find your current location - I've not actually tested this outside yet, so I've no idea if it actually follows you around after initial locate...

#### USE_SOUND
Play sounds via RasPi's [current sound-source](http://www.linuxcommand.org/man_pages/amixer1.html)

#### USE_CAMERA
The Pip-Boy's second tab - 'Items' in game - is replaced with 'V.A.T.S.', which shows a stream from the Raspberry Pi camera module (if connected)

#### USE_SERIAL
The app will look for and communicate with a custom controller that I am building.
The Arduino code running this controller is also included in this repository.

####QUICKLOAD
If true, the app will skip through the RobCo startup sequence and not show the Pip-Boy splash-screen.

#### FORCE_DOWNLOAD
If true, map/place data will be downloaded

###WIDTH/HEIGHT
The screens are rendered at this resolution before being scaled up to the system's screen-size.

### defaultPlace
If GPS position is unavailable, this address is used as your current position on the map-screens.

### Player Data
Set PLAYERNAME and PLAYERLEVEL to your own name and level :)