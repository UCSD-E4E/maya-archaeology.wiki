Welcome to the Maya Archaeology project!  This is a project under UC San Diego's Engineers for Exploration research program.

Our goal is to develop a portable and accessible system for archaeologists to document excavations quickly and accurately by generating 3D computer models of them.  Currently we are experimenting with using mobile remote sensing technologies and different reconstruction algorithms, and testing with archaeologists studying ancient Maya temples in Guatemala.

Refer to the [Engineers for Exploration website](http://e4e.ucsd.edu/maya-archaeology) for more general info about the history of the project.

# Goals
Ideally our proposed system would be:
1. Accurate
 - The 3d models we generate will be used for documentation.  Currently we are testing the accuracy of our data collection methods (refer to Summer 2017 work).
 
2. Portable
 - It is costly and inconvenient to bring large and heavy equipment to the field sites, but portability especially becomes a must for the Maya temple expeditions. Since archaeologists must excavate these temples to access them, and the resulting tunnels in the temples can get small and narrow (sometimes requiring crawling to get through!).  The tunnels are not suitable for wheeled robots and can get too small for small aircrafts, so the easiest alternative so far are humans.

3. Gets real-time results
 - Expeditions to the field site are not easily accessible, i.e. once a year; this gives rise to the possibility that while scanning a part of a Maya temple, there is not enough data to complete the model for it (i.e. we missed capturing a certain angle of a mask).  Real-time results would alert us of this situation and be able to complete the model on-site, instead of finding out there is a hole in the model a couple months later while processing the data, and having to wait until next year to try again.

4. Affordable
 - We want to eventually hand over this system for archaeologists to use, so expensive equipment should not be a barrier.

5. Simple to use
 - Ideally, archaeologists would be able to use this system on their own without too much technical knowledge or expertise.  Thus in the end, our system should be easy to setup and should have a user-friendly interface.

6. Quick
 - To limit the cost of an expedition and for the archaeologists' convenience, data collection should be as quick as possible while maintaining accuracy.

The systems that we are using currently give us point clouds (set of 3d points), but eventually we will want to generate meshes from these (connecting these 3d points with faces) so that they can be easily viewed and worked with (especially for 3d printing/VR).

# Past work

## LIDAR

In previous years we have used a FARO LIDAR to get point clouds of Maya temples.  This generates a `.ptx` file which may be converted to other point cloud formats with FARO software.  Since these scans tend to give very dense point clouds, it's easier to work with them after downsampling.

In the future, we may explore using a portable LIDAR machine (i.e. Quanergy LIDARs used for aerial surveys for ancient Maya civilization in Guatemala) to scan the tunnels; although this would output sparser models, it might still prove to be superior in accuracy. 

## Structure from Motion (SfM)

SfM takes in a set of still 2d images of a 3d object at different angles, and outputs a 3d computer reconstruction of that object.  This works by finding common features across these images, and based on how they appear in each image, calculating where the features are in 3d space to convert it to a 3d point. 

In past years we have tried to focus on optimizing SfM so that ideally it can run in real-time so that on the field, researchers can see if they've collected enough data.  We tried to parallelize the Bundle Adjustment step of an SfM toy library (at https://github.com/royshil/SfM-Toy-Library ) and tried to port it to a GPU using ArrayFire, but we only worked on the pre-processing step to the OpenCV call to Bundle Adjustment. 

More recently, we have been using the commercial software Agisoft for SfM.  You can access Agisoft from the desktop in the SEALab.  SfM still has the drawback of not getting us real-time results, but it can generate meshes, overlay texture from photos onto 3d models, and is faster and cheaper than using LIDAR.

## Google Tango/Simultaneous Localization and Mapping (SLAM)

Instead of trying to optimize SfM, we've also tried using Simultaneous Localization and Mapping (SLAM) to generate a 3d computer model.

SLAM is traditionally used for robot exploration.  A robot running SLAM in an unknown environment will generate a map of its surroundings using sensor data such as RGB images, depth maps, and location (position, heading, etc), and use this map to go around.  As the robot moves, it updates its own map, and uses that map to navigate.

SLAM is helpful because the map, which can be a 3d computer model, is generated in real-time.  But the results might not be that accurate, and it's easy for SLAM to lose track of where it is, i.e. if the camera recording moves too fast or is bumpy.

In past years we have run the SLAM algorithms Kinfu and InfiniTAM on the Google Tango for scanning.  However for InfiniTAM, integrating motion estimation is not yet stable.

## Cameras

We have been working with different RGBD cameras (records red, green, blue, and depth) for our SLAM algorithms.  Our ideal camera would be accurate, lightweight, and with a large field of view.  To increase the field of view, it is possible to use different types of lens (i.e. fisheye lens, which is what the Intel Realsense and the Google Tango use), or use multiple synchronized cameras.

### Intel Realsense

We have worked with the Intel Realsense R200, SR300, and ZR300 cameras.  These cameras work in RGBD and are lightweight and portable.  Also, the ZR300 has a built-in IMU. However, the video quality of these cameras is not as good as the Microsoft Kinect cameras.  Recently, we tested the SR300 and ZR300 cameras in Guatemala; the data looks noisier than that recorded by the Kinects.

There are corresponding Realsense ROS launch files for the various SLAM algorithms we are testing (i.e. to run RTAB-MAP with the Realsense, use `~/workspace/maya_archaeology/rtabmap/rtabmap_realsense.launch`).  Be sure to toggle the SR300 parameter as necessary.

### Microsoft Kinect

We also are working with the Microsoft Kinect v1 and v2 cameras.  These do not have built in IMUs and are bulkier than the Intel Realsense cameras, but they have better video quality.

There are separate Kinect ROS launch files for the Kinect v1 and v2 (i.e. `~/workspace/maya_archaeology/rtabmap/rtabmap_kinectv1.launch` and `~/workspace/maya_archaeology/rtabmap/rtabmap_kinectv2.launch`). Kinect v1 is handled with [freenect_stack](http://wiki.ros.org/freenect_stack) and Kinect v2 is handled with [libfreenect2](https://github.com/OpenKinect/libfreenect2).

## Portability/lighting (Ghostbusters backpack)

Students from Spring 2017 CSE 145/237D made a backpack setup to make it easier to bring and use our equipment in the field.  Prior to this,  scanning the tunnels of the Maya temple required holding a laptop in one hand and holding a Kinect camera in the other, which was cumbersome.  The backpack setup allowed us to run SLAM algorithms from a laptop in the backpack; a tablet was remotely connected to the laptop for the user to hold in order to access the laptop.  This tablet was attached to a rig that included an LED panel for lighting.

Lighting for SLAM/SfM is important for the quality of the outputted model.  Hard shadows can be mistakened for features, and the range of the light limits how much the camera can pick up, so ideally we want our lighting to have as far of a range as possible, eliminating/softening as many shadows as possible, but still be low-powered and portable.

A [quick Google search on rendering light](https://blender.stackexchange.com/questions/18697/lighting-without-highly-visible-shadows) suggests
 - Large light source
 - Multiple lights
 - Environment lighting

# How accurate is SLAM?

In Summer 2017, we looked into how models of ancient Maya temples generated from SLAM algorithms used in the E4E expedition to Guatemala this past June compared to models generated by LIDAR from expeditions in 2014 and 2015, and other past models generated by SfM.  Although we plan to use SLAM in the field to check the thoroughness of data collection at the site, we wanted to quantify how accurate these SLAM generated models are.  If they are accurate enough, we could just use SLAM to generate point cloud models in real-time and just hand these over to archaeologists after just meshing them.  Otherwise, we would have to work on making the models more accurate - whether it be through improving our data collection equipment, filtering our data, or trying other reconstruction algorithms.

We started by inputting the data files collected past June into different SLAM algorithms (see Section 2: SLAM Algorithms for a list).  Taking the outputted point cloud models from these SLAM algorithms, we then aligned them against their corresponding LIDAR models (see Section 3: Registration algorithms), and then computed how far apart the SLAM models were to the LIDAR models (see Section 4: Calculating error).

# Exhibitions
As these Maya temple excavations are fragile and not regularly open to the public, these computer generated models are valuable in sharing this part of history with others.  Here are some ways these models can be used.

## VR
These models can be the setting of an interactive virtual reality experience where people can explore the excavations.  This may be demonstrated in museums and schools so that people can learn more about the ancient Maya, and get a peek of what goes on in archaeological fieldwork.  We are looking into ways to nicely downsample and mesh our tunnel point cloud models so that a virtual reality environment can handle them without crashing.

## 3D Printing
Parts of the Maya temples, such as the carved masks on the walls of the temple, can be recreated and displayed in museums as 3D printed figures.  We have been able to print a mask from an SfM model so far, but we are still trying to figure out the best way to print other models.  A possibility is that in order to print a life-size mask, we would have to break up the mask into smaller pieces, and fit them together.  In this way, we could also offer others the chance to contribute to the preserving history through crowdsourced projects to recreate these masks for museums as well.  The difficulty in doing this. however, is finding the best way to separate the pieces so that they can fit together seamlessly.

## Meshing
Another difficulty we have is that the models that we generate from the field cannot be directly used in VR or 3D printing, since they are point clouds (sets of points in 3D space).  The models must be cleaned up (removing outlier points) and converted to meshes first (generating faces between the points).  Currently we are trying to find a good meshing algorithm for the models and/or best techniques in creating these meshes (i.e. how to best cut point clouds to help with meshing).