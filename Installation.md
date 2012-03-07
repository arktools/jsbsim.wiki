# Installation Packages

Visit the Downloads page for packages on various operating systems.

https://github.com/jgoppert/jsbsim/downloads

Or on the jsbsim github homepage:

[[images/Downloads.png|width=532px]]

## Windows
[[images/jsbsim-nsis.png|width=400px]]

## Mac
[[images/jsbsim-app.png|width=191px]]

### Pkg installer ###

This includes both the command line version and the GUI. 

1. Download the Darwin .dmg. 
2. Mount the .dmg by double clicking. A window should open automatically. 
3. In the .dmg window, double click to open the .mpkg.
4. Click Continue, Continue, Continue, Agree, and Continue. 
5. You may click Customize to choose which components to install:
    * Runtime: the trimming software and data files. 
    * Dev: static library and headers for development use. 
6. Click Install to install the software. Administrator rights are required. 

### Using the software ###
* To run the **GUI** version, go to /Applications and double click `jsbsim-gui.app`. You may drag it to the Dock if you prefer. 
    * The **GUI** requires QT. 
    * Known issues: Trim states are saved by default to /Applications. This can be changed under Output > Output Path. 
* To run the **command line** version, open Terminal and type `jsbsim-cmd`. 
    * If this doesn't work, add `/usr/local/` to your Path environmental variable. 


## Debian/ Ubuntu Linux
[[images/jsbsim-deb.png|width=400px]]

## Generic Linux
[[images/jsbsim-tarball.png|width=400px]]