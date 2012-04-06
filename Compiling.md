JSBSim currently has been compiled on the following platforms. Please follow the links below for further instructions on that platform.

* [[Linux | Compiling Linux]]
* [[Windows | Compiling Windows]]
* [[MinGW | Compiling MinGW]]
* [[Mac OSX | Compiling Mac OSX]]


# Mac OSX

### Install macports

http://www.macports.org/

### Edit macports config 

    vi /opt/local/etc/macports/macports.conf

Set universal architectures:

   universal_arches = i386 ppc x86_64



### Install dependencies

Grab a newer gcc compiler first:

   sudo port install gcc44 +universal

Then install dependencies:

   sudo port install OpenSceneGraph-devel +universal
   sudo port install qt4-mac-devel +universal
