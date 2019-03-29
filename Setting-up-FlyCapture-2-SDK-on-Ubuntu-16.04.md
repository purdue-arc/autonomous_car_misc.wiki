## Setup
### Download files from PointGrey and unpack
Download correct version of FlyCapture2 SDK from [Point Grey's Download Page](https://www.ptgrey.com/support/downloads)
### Install SDK
`sudo ./install_flycapture.sh`  
If it asks about setting udev rules, you can skip if you previously set them while setting up libdc1394
### Test
run the sdk with `flycap`  
It should open a window and list the attached cameras

## Debug Tips
### Missing Packages
If it fails to install, it will list the missing packages, so go ahead and install them:
(example from my pc):  
`sudo apt-get install libgtkmm-2.4-1v5 libglademm-2.4-1v5`  
`sudo apt-get install libgtkmm-2.4-dev libglademm-2.4-dev libgtkglextmm-x11-1.2-dev`  
### Can only be run as root
Setup the udev rules as said in the libdc1394 guide, or run the provided script  
`/.flycam2-conf`   
