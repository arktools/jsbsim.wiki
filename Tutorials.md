#Tutorials

## JSBSim Scripting Tutorial/ Interface with FlightGear

### Grab the code.
`git@github.com:jgoppert/jsbsim.git`

### Build the code.
`cd jsbsim`
`mkdir build`
`cd build`
`cmake ..`

### Install FlightGear.
'sudo apt-get install flightgear'

### Start FlightGear in External FDM Mode

`cd ..`

You should now be in the jsbsim root folder.

`./fgrunExt.sh localhost 1 c172p`

This starts FlightGear ready for external data packets from jsbsim using a c172p model.

### Start JSBSim

`./build/bin/JSBSim --script=scripts/easystar_cruise_steady_turn.xml --logdirectivefile=data_output/flightgear.xml`

This starts JSBSim, initializes the easystar aircraft. Trims it, linearizes it, and simulates a steady turn for 100 seconds. The output is sent to the udp port 6001 at 100 Hz.