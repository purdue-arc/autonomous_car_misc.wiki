## Setup for Ubuntu 16.04
### Install required dependencies
`sudo apt-get install libgnomeui-dev libsdl1.2-dev libraw1394-dev`  
### Install optional dependencies
`sudo apt-get install ftplib-dev` (needed to have ftp server support)  
`sudo apt-get install  libxv-dev` (more info needed)  
`sudo apt-get install libtiff5-dev` (needed to export TIFF images)  

### Install Coriander
Download Coriander from [SourceForge](https://sourceforge.net/projects/coriander/)  
`/.configure`  
`make`  
`sudo make install`