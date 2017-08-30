## ORBSLAM2

Source: https://github.com/raulmur/ORB_SLAM2

ORBSLAM2 only saves (key) trajectory of the camera for user. These scripts are intended to generate 3D models in the form of point cloud based on the trajectory file and corresponding video recorded in ROS bag file.

The folder works as an empty template. 

Before running the scripts, put the trajectory file(.txt) and bag file(.bag) into the folder. Build the two .cpp applications by

```
cd apply_trans_matrix
mkdir build
cd build
cmake ..
make
```

```
cd downsample
mkdir build
cd build
cmake ..
make
```

Then run
```
python run.py <.bag file> <.txt trajectory file>
```

The result will be stored in downsampled_1.ply.

### Notes: 

These scripts depend on pcl library.

You can change the downsample rate by modifying the parameters of setLeafSize() function in downsample.cpp

These specific scripts work only for Kinect version 1. To make it work for different cameras, you need to change generate_pointcloud_kinect1.py file. Substitute focalLength, centerX, centerY, scalingFactor with your camera specs. 

You also need to modify get_time_stamp_and_depth_images.py to choose the right rostopic.  
Maintained by [Danbing Zhu](https://github.com/DanbingZhu)



