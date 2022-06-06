In order to make Audio Player and PeppySpectrum work together the following steps should be done:

1. **Create named pipe**.
2. **Configure peppyalsa plugin**.
3. **Configure Audio Player**.
4. **Configure PeppySpectrum**.

### Create named pipe
To create the named pipe run the following command in the folder /home/pi:
```
mkfifo myfifosa
```

### Configure peppyalsa plugin
The details about peppyalsa plugin configuration can be found on its [wiki pages](https://github.com/project-owner/peppyalsa.doc/wiki/Configuration)

### Configure Audio Player
The **peppyalsa** plugin should be specified as output device for the audio player. Here is the example for **aplay** player:
```
aplay -D peppyalsa audio_file.wav
```

### Configure PeppySpectrum
PeppySpectrum functionality can be modified by changing properties in the configuration file - config.txt. 
This file is located in PeppySpectrum root folder. It has four sections:

1. **Current**. The properties in this section define the current meter and random meter update interval. Can be modified by user.
2. **SDL Environment**. These properties define SDL environment variables.

#### Current.

Here are the default properties in the current section:
```
[current]
spectrum =
screen.size = medium
screen.width = 480
screen.height = 320
update.period = 10
max.value = 100
pipe.name = /home/pi/myfifosa
size = 30
update.ui.interval = 0.033
frame.rate = 30
depth = 32
exit.on.touch = False
use.logging = False
use.test.data =
```

The property 'screen.size' defines the meter resolution.
* small - 320x240 pixels
* medium - 480x320 pixels
* large - 800x480 pixels
* wide - 1280x400 pixels

If the property **exit.on.touch** is **True** the touch on screen or mouse click will cause exit from the PeppySpectrum.

The properties **screen.width** and **screen.height** can be used to embed PeppySpectrum into larger screens.

The property **polling.interval** defines how often PeppySpectrum retrieves data from the named pipe. The default value is 33 milliseconds. This is pretty reasonable value and probably should never be changed. It's calculated assuming that the frame rate is 30 fps. There is no sense to get the data more often than each frame is displayed in UI.

[<<Previous](https://github.com/project-owner/PeppySpectrum.doc/wiki/Installation) | [Next>>](https://github.com/project-owner/PeppySpectrum.doc/wiki/Spectrum-Anatomy)