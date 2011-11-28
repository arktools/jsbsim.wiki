#Tutorials

## JSBSim Scripting Tutorial/ Interface with FlightGear

### Install git

From the web: [git](http://git-scm.com/download)

Using apt-get.
```shell
sudo apt-get install git-core
```

### Grab the code.
```shell
git clone git://github.com/jgoppert/jsbsim.git
```

### Build the code.
```shell
cd jsbsim
mkdir build
dd build
cmake ..
```

### Install FlightGear.
```shell
sudo apt-get install flightgear
```

### Start FlightGear in External FDM Mode
```shell
cd ..
```
You should now be in the jsbsim root folder.
```shell
./fgrunExt.sh localhost 1 c172p
```

This starts FlightGear ready for external data packets from jsbsim using a c172p model. It is listening for UDP packets on port localhost:6001.

### Start JSBSim

```shell
./build/bin/JSBSim --realtime --script=scripts/easystar_cruise_steady_turn_simplex.xml --logdirectivefile=data_output/flightgear.xml
```

This starts JSBSim, initializes the easystar aircraft. Trims it, linearizes it, and simulates a steady turn for 100 seconds. The output is sent to the UDP port 6001 at 100 Hz.

### The Data Output XML File
Located here: `data_output/flightgear.xml`
```xml
<?xml version="1.0"?>
<output name="localhost" type="FLIGHTGEAR" port="6001" protocol="udp" rate="100">
```

The port specifications can be modified in this file. The UDP packets use the internal flightgear fdm format.