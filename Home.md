### Introduction

**PeppySpectrum** is a software Spectrum Analyzer written in Python. It was originally developed as a screensaver 
for the [Peppy Player](https://github.com/project-owner/Peppy.doc/wiki). With minor modifications it became a stand-alone application. PeppySpectrum receives volume data from media players (e.g. vlc) via named pipe.

<p align="center">
[[https://raw.githubusercontent.com/project-owner/PeppySpectrum.doc/main/images/spectrums.png|alt=spectrums]]
</p>

### Key Features
Here are the key features of the program:
- Written in Python.
- Pygame and Pillow libraries have been leveraged for the UI purposes.
- UI is available in four resolutions 320x240, 480x320, 800x480, 1280x400 pixels.
- Allows to add your own analyzers in custom resolution.
- The input for the program is the data from the named pipe. That signal should be provided by the [peppyalsa](https://github.com/project-owner/peppyalsa.doc/wiki) plugin.
- Open-source. All source files are available on [Github](https://github.com/project-owner/PeppySpectrum).
- The fixed data is available for the testing and tuning purposes.

[Next>>](https://github.com/project-owner/PeppySpectrum.doc/wiki/How-It-works)

