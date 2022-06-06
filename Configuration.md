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
This file is located in PeppySpectrum root folder. It has two sections:

1. **Current**. The properties in this section define the settings common for all spectrums.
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

* **spectrum** - this property is empty by default. In this case all spectrums defined in the file spectrum.txt will be displayed in the loop. Each individual spectrum can be listed in this property. In this case only listed spectrums will be displayed. For example only two spectrums will be displayed for the following property:
```
spectrum = s.1, s.2
```

* **screen.size** - defines the spectrum resolution.

- small - 320x240 pixels
- medium - 480x320 pixels (default)
- large - 800x480 pixels
- wide - 1280x400 pixels

This property is the folder name which keeps the file spectrum.txt and spectrum image files. For example if custom spectrum was defined in folder **my-super-spectrum** then the property should be defined like this:
```
spectrum = my-super-spectrum
```
* **screen.width** and **screen.height** - these properties define the resolution of the parent container for the spectrum. That allows to embed PeppySpectrum into larger screens.
* **update.period** - this property defines in seconds the time interval for replacing of one spectrum by another.
* **max.value** - the property defines the maximum value for the signal coming from the named pipe. This value should be equal to the value defined for the **peppyalsa** configuration.
* **pipe.name** - defines the ame of the named pipe which serves the data from the **peppyalsa** plugin.
* **size** - the number of the frequency bands. This value should be equal to the value defined for the **peppyalsa** configuration.
* **update.ui.interval** - the time interval in seconds which defines how often spectrum reads data from the named pipe.
* **frame.rate** - the display frame rate
* **depth** - the color depth
* **exit.on.touch** - **True** the touch on screen or mouse click will cause exit from the PeppySpectrum.
* **use.logging** - **True** - the log messages will be saved in the log file **peppyspectrum.log** and printed on console. **False** - no log messages.
* **use.test.data** - this property can be used for testing purposes. It defines the constant/fixed spectrum data which doesn't change over time. There are three sets of the data **test1**, **test2** and **test3**. Only one should be defined at a time, for example:
```
use.test.data = test1
```

#### SDL Environment.

Here are the default properties in this section:
```
[sdl.env]
framebuffer.device = /dev/fb1
mouse.device = /dev/input/touchscreen
mouse.driver = TSLIB
mouse.enabled = True
video.driver = dummy
video.display = :0
double.buffer = True
no.frame = False
```

[<<Previous](https://github.com/project-owner/PeppySpectrum.doc/wiki/Installation) | [Next>>](https://github.com/project-owner/PeppySpectrum.doc/wiki/Spectrum-Anatomy)