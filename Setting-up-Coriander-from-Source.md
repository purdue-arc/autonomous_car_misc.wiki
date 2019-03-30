## Setup for Ubuntu 16.04
### Install required dependencies
`sudo apt-get install libgnomeui-dev libsdl1.2-dev libraw1394-dev`  
### Install optional dependencies
`sudo apt-get install ftplib-dev` (needed to have ftp server support)  
`sudo apt-get install  libxv-dev` (more info needed)  
`sudo apt-get install libtiff5-dev` (needed to export TIFF images)  
`sudo apt install libcanberra-gtk-module` (needed on Jetson)  

### Install Coriander
Download Coriander from [SourceForge](https://sourceforge.net/projects/coriander/)  
`/.configure`  
`make`  
`sudo make install`

## Debug Tips
### Configure error on new systems
`configure: error: cannot guess build type; you must specify one`  
Go to the two web addresses specified and download the config files. Rename them as config.guess and config.sub. Re-run the `./configure` command continue with the install.

### USB Transport error
check your cables