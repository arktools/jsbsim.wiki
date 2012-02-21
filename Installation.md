# Installation Packages

Visit the Downloads page for packages on various operating systems.

https://github.com/jgoppert/jsbsim/downloads

[[images/Downloads.png|width=532px]]

## Windows
[[images/jsbsim-nsis.png|width=400px]]

## Mac
[[images/jsbsim-dmg-pkg.png|width=400px]]

### App bundle ###

This version allows a user to open the JSBSim GUI from the Applications directory. It is the only option if a user does not have administrator access. 

1. Download the OSX .dmg. 
2. Mount the .dmg by double clicking. A window should open automatically. 
3. In the .dmg window, drag and drop "jsbsim.app" onto the Applications alias. 
4. Open jsbsim.app from Applications by double clicking. Drag it to the dock if you prefer. 
5. Known issue: the aircraft data cannot be accessed via the file browser `...`
To use an aircraft other than the F16, paths must be manually modified. 

### Pkg installer ###

This version installs to /usr/local/ and is accessible via command line. It most likely requires administrator access to install. 

1. Download the Darwin .dmg. 
2. Mount the .dmg by double clicking. A window should open automatically. 
3. In the .dmg window, double click to open the .pkg.
4. Click "Continue", "Agree", and "Install" as necessary to install the software. Administrator rights are required to install this software. 
5. To run the software, open Terminal and type `JSBSimGui`. 
6. If this doesn't work, add `/usr/local/` to your Path environmental variable. 

## Debian/ Ubuntu Linux
[[images/jsbsim-deb.png|width=400px]]

## Generic Linux
[[images/jsbsim-tarball.png|width=400px]]