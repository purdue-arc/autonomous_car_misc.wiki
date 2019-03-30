## Setup on Ubuntu 16.04
### Install libusb-1.0
`sudo apt-get install libusb-1.0`

### Install libdc1394
Download from [SourceForge](https://sourceforge.net/projects/libdc1394/)  
run:  
`./configure`
Make sure it has IIDC-over-USB support. If not, check libusb-1.0  
`make`  
`sudo make install`  

### Test libdc1394
test example code:  
`cd examples`  
`./helloworld`

## Possible Errors and Debug Help
### Set debug variable
setting the environment variable, `DC1394_DEBUG` to `1` may help in debugging  
`export DC1394_DEBUG = 1`  
### Admin privileges
Try with root priviledges by running `sudo ./helloworld`
If this works, add yourself to the `video` group:  
`sudo adduser james video`  
Set the udev rules:  
`sudo gedit /etc/udev/rules.d/10-ptgrey.rules`  
`# Make Point Grey Chameleon 3 accessible to video group`  
`SUBSYSTEM=="usb", ATTR{idVendor}=="1e10", ATTR{idProduct}=="3300", GROUP:="video"` (ids can be found in from `lsusb`)  
reload udev rules:  
`sudo udevadm control --reload`  
Then log out / back in and unplug / plug in the camera




