## Setup on Ubuntu 16.04

Steps:
### Install libusb-1.0
`Sudo apt-get install libusb-1.0`

### Install libdc1394
Download from [SoureForge](https://sourceforge.net/projects/libdc1394/)  
run:  
`./ configure`
Make sure it has IIDC-over-USB support. If not, check libusb-1.0  
`Make`  
`Sudo make install`  

### Test libdc1394
test example code:  
`Cd examples`  
`./helloworld`  
Possible Error:
`libdc1394 warning: usb: Failed to open device for config ROM`  
`libdc1394 warning: Failed to get config ROM from usb device`  
`libdc1394 error: No cameras found`  
Solution:  
You must check your udev rules:  
