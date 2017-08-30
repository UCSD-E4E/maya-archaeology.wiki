After registering the reading model(p) to the reference model(q), a metric must be used to determine the accuracy of the reading model based on the reference. The two metrics used were the point-to-point and point-to-plane errors. 
<p align="center">
  <img src="https://github.com/UCSD-E4E/maya-archaeology/blob/master/images/p2p.png" /> 
  <img src="https://github.com/UCSD-E4E/maya-archaeology/blob/master/images/p2pl.png" />
</p>
The two images depict point-to-point distance (left) and point-to-plane distance(right)

### Point-to-Point Error
The point-to-point error takes every point in the reading(p<sub>i</sub>), applies the transformation matrix (rotation matrix R and translation matrix t), and finds the closest corresponding point in reference(q<sub>i</sub>). Then it calculates the square of the Euclidean distance and sums over all N such pairs. 
<p align="center">
  <img src="http://mathurl.com/y9g3fh2h.png" />
</p>  
When the models are identical, the error would be zero. However, this error itself does not hold too much information about the quality of the registration itself. Instead, the root mean square error (RMSE) is calculated, which gives the average distance error between the two point clouds, in this case, in meters. It's calculated:
<p align="center">
  <img src="http://mathurl.com/y9ddbts8.png" />
</p>  

### Point-to-Plane Error
The point-to-plane error takes every point in the reading(p<sub>i</sub>), applies the transformation matrix (R, t), and finds the closest corresponding point in reference(q<sub>i</sub>) and the unit normal(n<sub>i</sub>) at q<sub>i</sub> by using local points to fit a plane. Then RMSE is calculated over all N such pairs. 
<p align="center">
  <img src="http://mathurl.com/y924pplp.png" />
</p>  
The insight behind optimizing over this metric is that "using point-to-plane distance instead of point-to-point lets flat regions slide along each other." [Chen & Medioni 91]
Compared to point-to-point error, this has the advantage of smoothing out outliers by taking distance to a plane of local points rather than the specific point. This can eliminate computing distances to these anomalies.

### Computing Cloud Errors 
PCL has a small binary `pcl_compute_cloud_error` that can compute the RMSE between two point clouds. The RMSE can be calculated with point-to-point distances or with point-to-plane distances. It is expected that the point-to-plane calculation is more accurate for our usage, because although the tunnels in Maya temples have bumpy, rocky walls, the walls are overall still generally flat; point-to-point calculations would be better for situations that don't have such room-like structure, such as comparing two spherical objects.

Since `pcl_compute_cloud_error` can only work with `.pcd` files, for convenience, we have scripts that take in `.ply` and `.vtk` files, automatically convert them to `.pcd`, find the RMSE between two models, and converts the output to `.ply`, which can be opened in CloudCompare.

Written by [Waseem Khan](https://github.com/waseemkhan96) and [Proud Heng](https://github.com/proudh) 