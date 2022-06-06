To start PeppySpectrum run the following command in the terminal:
```
> python3 spectrum.py
```
If the current data source is 'pipe' and because of any reason the program cannot connect to the named pipe the following message will be printed out to the standard output:
```
cannot open pipe
``` 
The spectrum UI still will be displayed. If this happens you should fix the problem with pipe and restart PeppySpectrum.

If everything is OK you should be able to see UI with the animated meter reflecting the changing volume level.

To stop the PeppySpectrum either press Ctrl-C on the keyboard or close the window where program is running.

[<<Previous](https://github.com/project-owner/PeppySpectrum.doc/wiki/Adding-Your-Own-Spectrum) | [Next>>](https://github.com/project-owner/PeppySpectrum.doc/wiki/CPU-Usage)