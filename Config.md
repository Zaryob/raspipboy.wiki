# Configuration
Various interface options can be set by editing **config.py**.

These will be automatically set to False if the related hardware/libraries are missing, so this *should* work with the default settings.

* **FLAGS**
    * **USE_INTERNET**
        * Local maps for the current position, and the locations of some nearby places, will be automatically downloaded from Google on startup.
        * This data is cached, so won't be download this every time if the position stays the same.
        * The app *must* be run at least once with the internet connected, in order to download this data - once it has this cached data, it won't need to be connected to the internet again.
    * **USE_GPS**
        * Use GPS module, accessed via GPSD daemon.
        * This is used by map-modes to find your current location - I've not actually tested this outside yet, so I've no idea if it actually follows you around after initial locate...
    * **USE_SOUND**
        * Play sounds via RasPi's [current sound-source](http://www.linuxcommand.org/man_pages/amixer1.html)
    * **USE_CAMERA**
        * The Pip-Boy's second tab ('Items' in the original game) is replaced with 'V.A.T.S.', which shows a stream from the Raspberry Pi camera module (if connected)
    * **USE_SERIAL**
        * The app will look for and communicate with a custom controller that I am building.
        * The Arduino code running this controller is included along with the Python code.
    * **QUICKLOAD**
        * If true, the app will skip through the RobCo startup sequence and not show the Pip-Boy splash-screen.
    * **FORCE_DOWNLOAD**
        * If true, map/place data will be downloaded
* **WIDTH/HEIGHT**
    * The screens are rendered at this resolution before being scaled up to the system's screen-size.
* **defaultPlace**
    * If GPS position is unavailable, this address is used as your current position on the map-screens.
* **Player Data**
    * Set **PLAYERNAME** and **PLAYERLEVEL** to your own name and level :)
