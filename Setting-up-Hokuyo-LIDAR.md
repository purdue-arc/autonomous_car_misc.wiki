## Summary
Setup instructions for Hokuyo LIDARS and ROS  
Tested with a Hokuyo URG-10LX on Ubuntu 18.04 ARM

## Instructions
### Set up Static Connection
1. Go to Edit Connections
2. Add a new ethernet connection
3. Set to manual IP
4. Set IP to 192.168.0.15, subnet to 255.255.255.0, and gateway to 192.168.0.1
### Test network connection
Plug in the LIDAR and connect to the static network  
Attempt to ping the LIDAR with `ping 192.168.0.10`  
### Install ROS packages
`sudo apt-get install ros-melodic-urg-node`  
### Test ROS packages
start the required nodes:  
`roscore`  
`rosrun urg_node urg_node _ip_addres:=192.168.0.10`  
`rosrun rviz rviz`  
Within rviz, click add, and choose the lidar topic  
Change the transform to lidar

## Debug Tips
### Cannot ping LIDAR
Try resetting the LIDAR IP, as demonstrated in page 5 of the [Product Manual](https://www.hokuyo-usa.com/application/files/2414/7196/1936/UST-10LX_Specifications.pdf)  
1. Power the LIDAR using a 3 cell LiPo battery on the XT-60 connector  
2. Power the I/O system by connecting the red COM+ pin to +12V and grey COM- pin to GND  
3. Connect the light blue IP reset pin to ground for about two seconds then release  
At this point, the blue LED should blink, indicating the unit has reset
