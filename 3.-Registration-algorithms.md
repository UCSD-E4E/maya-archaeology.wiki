## Go-ICP Script
[Go-ICP](http://jlyang.org/go-icp/) is a registration algorithm for 3d point clouds with global optimization. However, it needs nornalized models in txt file format as input. This container with script does pre-processing to normalize (values in \[-1,1\]) any ply files passed as input, generate the registration matrix (GoICP), register the reading model to the reference model, and calculate the error between the two models using [PCL](http://pointclouds.org/).

(Generated Example) Error Heatmap between Two Head Scan 3d Point Clouds  
![error heatmap gif](https://github.com/UCSD-E4E/maya-archaeology/blob/master/images/error-p2pl.gif)

### To Setup Initially and Run:
Follow the instructions [here](https://hub.docker.com/r/wasd/go-icp-docker/) to setup a docker image for the dependencies

### Details about Running
Inside the docker container (/root/maya-archaeology/scripts/)  
Edit the config.txt to adjust the parameters for registration and then run
```
python go-icp.py reference.ply reading.ply
```
where for example reference.ply would be the Ground Truth (lidar model) and reading.ply would be a Test (slam model). The script should output point to point error (RMSE of distance between closest points) and point to plane error (RMSE of distance between a point and its closest point's plane)

### Viewing Results
Model Files will be located in 
```go-icp-script/models/```  
reference.ply (original reference model)  
mat.txt (transformation matrix file)  
reading-t.ply (transformed reading model)  
error-p2p.pcd (error model of point to point error)  
error-p2pl.pcd (error model of point to plane error)  

Make sure to copy the results in go-icp-script/models/reading (where reading is the name of the reading.ply file) to the $MODEL_DIR (/models in container) that was volume mounted to save the results.

If X forwarding is enabled when starting the docker container, after running the registration and generating a models folder inside go-icp-script folder, error pcd files in the go-icp-script/models folder can be viewed with pcl_viewer (gif above)
```
pcl_viewer error-p2pl.pcd
```
Otherwise, they can be converted to ply by running, for example:
```
pcl1.8_pcd2ply error-p2pl.pcd error-p2pl.ply
```
Maintained by [Waseem Khan](https://github.com/waseemkhan96/)


## libpointmatcher

Source: https://github.com/ethz-asl/libpointmatcher

libpointmatcher runs regular ICP but has many [preprocessing filtering options](http://libpointmatcher.readthedocs.io/en/latest/Datafilters/).  Registration is quick compared to Super4PCS and Go-ICP.  Note that libpointmatcher works with .vtk files.

To run libpointmatcher:
Prepare your workspace:
```
mkdir libpointmatcher-ws
cd libpointmatcher-ws
```

Grab the [Docker image](https://hub.docker.com/r/proudh/libpointmatcher-docker/) for libpointmatcher:
```
docker pull proudh/libpointmatcher-docker
```

Prepare a folder in the workspace for input models, and copy over the models needed.
Make sure that the models are in `.vtk` format.  If not, then use PCL to convert your models, i.e. `pcl_pcd2vtk`.
Note that `pcl_ply2vtk` might run into errors.  A workaround is to use `pcl_ply2pcd` then `pcl_pcd2vtk` instead, and/or make sure you're using the latest version of PCL (at the time of this writing it is PCL 1.8).
```
mkdir models
cp lidar1.vtk models/.
cp slam1.vtk models/.
```

Then make a config file with your desired data filters, and store this in your workspace.  Here are the contents of a config file `pointtoplane.yaml` we used, specifically setting the errorMinimizer to `PointToPlaneErrorMinimizer`:
```
readingDataPointsFilters:
  - SamplingSurfaceNormalDataPointsFilter:
      knn: 10
      keepDensities: 1
# We tried using the MaxDensityDataPointsFilter but it seemed to filter out too many points.
#  - MaxDensityDataPointsFilter

referenceDataPointsFilters:
  - SurfaceNormalDataPointsFilter
#  - MaxDensityDataPointsFilter

matcher:
  KDTreeMatcher:
    knn: 1

outlierFilters:
  - TrimmedDistOutlierFilter:
      ratio: 0.9

errorMinimizer:
  PointToPlaneErrorMinimizer

transformationCheckers:
  - CounterTransformationChecker:
      maxIterationCount: 40
  - DifferentialTransformationChecker:
      minDiffRotErr: 0.001
      minDiffTransErr: 0.01
      smoothLength: 4

inspector:
  NullInspector
# When uncommented, the following generates the point clouds step by step during the registration process.
#  VTKFileInspector:
#     baseFileName : vissteps
#     dumpDataLinks : 1
#     dumpReading : 1
#     dumpReference : 1

logger:
  FileLogger
```

Then to run the Docker container:
```
docker run -v ~/libpointmatcher-ws/:/libpointmatcher-ws/ -w=/libpointmatcher-ws/ proudh/libpointmatcher-docker time -p /Libraries/libpointmatcher/build/examples/pmicp -v --config /libpointmatcher-ws/pointtoplane.yaml /libpointmatcher-ws/lidar1.vtk /libpointmatcher-ws/slam1.vtk 
```

Maintained by [Proud Heng](https://github.com/proudh)

## NICP

NICP is a library for point cloud registration. We have a [Docker image](https://hub.docker.com/r/proudh/nicp-docker/) for running some sample NICP programs such as the NICP viewer. However, due to time constraints it was easier to work with the other registration algorithms we set up already, so we ended up not using it.


## Super4PCS

Super4PCS is an optimized version of the registration algorithm 4PCS.

Source: https://github.com/nmellado/Super4PCS

To run Super4PCS with Docker:
Prepare your workspace:
```
mkdir super4pcs-workspace
cd super4pcs-workspace
```

Grab the [Docker image from Docker Hub](https://hub.docker.com/r/proudh/super4pcs-script/):
```
docker pull proudh/super4pcs-script
```

Then prepare a folder in the workspace for input models, and copy over the models needed:
```
mkdir models
cp lidar1.ply models/.
cp slam1.ply models/.
```

Make an inputs text file. This info can also be found by running `./s4p-register.sh -h`:
Each line in the input .txt file is formatted like so:
```
<referenceRelativeFilepath1> <readingRelativeFilepath1> [outputRelativeFilepath1] [overlap] [delta] [time] [# of samples]
<referenceRelativeFilepath2> <readingRelativeFilepath2> [outputRelativeFilepath2] [overlap] [delta] [time] [# of samples]
...
```
  where `<referenceFilepath>` is the location of the .ply reference/source point cloud
    relative to the input root filepath,
    
  `<readingFilepath>` is the location of the .ply reading/target point cloud
    relative to the input root filepath,
    
  `[outputFilepath]` is the directory where the log file and aligned reading point cloud
    will be stored relative to the output root filepath,
    (default: `outputRootFilepath/<currentTime>`)
    
  and the rest are Super4PCS options.
  
  (default: overlap = 0.6, delta = 0.03, time = 10000, samples = 10000)
  
To omit an optional option and use defaults, enter `-`.

And run the Docker image with your desired parameters. For example:
```
docker run -v ~/super4pcs-workspace/:/s4p-docker/ -w=/s4p-docker/ proudh/super4pcs-script /e4e-maya/registration/s4p-register.sh /s4p-docker/inputs.txt -i /s4p-docker/models/ -o /s4p-docker/ -s /e4e-maya/general -v 
```

Usage for the Super4PCS script is as follows (info can also be found by running `./s4p-register.sh`):
```
USAGE: ./s4p-register.sh <input txt file> [-i input root filepath] [-o output root filepath] [-s = scripts filepath] [-d = create root folder with today's date] [-v = verbose] [-k = keep output]
where options are:
<input txt file>: .txt file specifying each Super4PCS registration run.
  Run ./s4p-register.sh -h for more details on how to format this file.
[-i input root filepath]: root directory where reading/reference point clouds will be read.
  (default: S4P_INPUT_ROOT)
[-o output root filepath]: root directory where outputted logs
  and aligned reading point clouds will be read.
  (default: S4P_OUTPUT_ROOT)
[-s scripts filepath]: directory where get_pcl_error.sh and pcl_convert.sh are stored
  (default: REG_SCRIPTS_PATH)
[-d]: create a folder in the output root filepath with today's date and store all output in this folder
  (default: do not create folder)
[-v]: verbose mode. Prints info during runtime
  (default: not verbose)
[-k]: keep outputted point clouds from registration and computing error, i.e. aligned reading models
  and reference models with error intensity colors, in pcd and ply. Note that this might take up a lot
  of memory if your models are huge!
  (default: don't keep)
```

To run Super4PCS manually:
```
Usage: ./Super4PCS -i input1 input2
	[ -o overlap (0.20) ]
	[ -d delta (5.00) ]
	[ -n n_points (200) ]
	[ -a norm_diff (90.000000) ]
	[ -c max_color_diff (150.000000) ]
	[ -t max_time_seconds (10) ]
	[ -r result_file_name (output.obj) ]
	[ -x (use 4pcs: false by default) ]
```

Note that 4PCS is also built-in to Super4PCS and can be run using the flag `-x`.

Maintained by [Proud Heng](https://github.com/proudh)