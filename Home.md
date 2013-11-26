# RasPipBoy
*by **Neal D Corbett***

This is the documentation for the **RasPipBoy** [Pip-Boy 3000 UI](http://www.youtube.com/watch?v=2iHNDYLm9-A&list=PLickeZlNSDh1gQIhxbzHKZVxq465AhWfz&index=1) written in Python for the [Raspberry Pi](http://www.raspberrypi.org/).

## Contents

## Thanks and asset-sources:
* This project was developed using the [Adafruit WebIDE](http://learn.adafruit.com/webide/), which I've found to be invaluable for working directly on the Pi.
* Thanks to [R Grieve](https://bitbucket.org/grieve) for his [PypBoy](https://github.com/grieve/pypboy) which served as inspiration and an early template for this project - I started out attempting to bugfix and extend that before deciding to start this project from scratch :)
* Many thanks to [Bethesda](http://bethsoft.com/en-gb) for developing the excellent [*Fallout 3*](http://fallout.wikia.com/wiki/Fallout_3), the game the [Pip-Boy 3000](http://fallout.wikia.com/wiki/Pip-Boy_3000) originally comes from.  I've used various textures and sounds from the game (I'm *hoping* they'll turn a blind eye to my distributing those, if they notice!)
* I've included a chunk of a script from the [GDAL library](http://www.gdal.org/) (gdal2tiles.py) that I'm using to convert between pixels/meters/latitudelongitude coordinates.  I found this bit on a page somewhere, and it did the job; I don't know if there's a full working GDAL library for the RasPi, so I've just kept it instead of listing that as a requirement.
* Thanks to [D Jones](https://github.com/waveform80) for his [PiCamera](https://pypi.python.org/pypi/picamera) library, and for [helping me](http://www.raspberrypi.org/phpBB3/viewtopic.php?f=43&t=56478) get it to work.
* This project uses the [Monofonto](http://www.dafont.com/monofonto.font) font to display text, matching the font used by the 'original' Pip-Boy.  It also uses a custom version with tweaked kerning that I made to better match the in-game graphics.
* The splash-screen jingle is [tada.wav](http://www.youtube.com/watch?v=G7YiwTpQdT8) sculpted into an approximation of the [*Fallout 3* opening theme](http://www.youtube.com/watch?v=Hl5xbFXrFU4#t=13) :D
