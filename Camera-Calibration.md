`sudo apt-get install ros-melodic-camera-calibration`  
`rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.087 --approximate=0.01 --no-service-check right:=/stereo/right/image_raw left:=/stereo/left/image_raw left_camera:=/stereo/left_node right_camera:=/stereo/right_node`  
 
## For use with Kalibr:
https://github.com/ethz-asl/kalibr/wiki/installation  
`sudo apt-get install libv4l-dev libblas-dev liblapack-dev`  
`sudo apt-get install python-numpy python-scipy python-matplotlib`  
`sudo apt-get install python-igraph`  
`sudo apt-get install python-imageio`  

`kalibr_calibrate_cameras --bag calib_1__2019-04-21-22-30-07.bag --topics /stereo/left/image_raw /stereo/right/image_raw --models pinhole pinhole --target april_grid_small.yaml`  




