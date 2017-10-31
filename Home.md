## First Heading Angle Dataset for PTW  safety !

The acronym PTW (Powered Two-Wheeler) is used to describe the set of vehicles constituted for:
* electric bicycles or pedelecs
* mofas and mopeds
* scooters
* motorcycles
* tilting vehicles
 
This stereo video dataset contains ground truth information. The ground truth allows to assess computer vision or machine vision algorithms against the 6 DoF orientation information of the scene. 


## Conceptual explanation of the contents of the dataset
In the next pictures is showed a representative example using the "satellite marker" method. After that, an accurate tridimensional localization of the marker on the top of the car (checkerboard) provides ground truth regarding to the car pose.

![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Idea.png)

Detection of the satellite marker in a single frame of a video stereo sequence.
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Toy%20panel%20orientation.png)

Coordinates reference system:
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Fig3b.png)


**Remark:** all the videos provided in the dataset are rectified.

The number displayed within the 3D pose of the marker corresponds to the frame number in the stereo video sequence. 
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Extrinsic01.png)
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Extrinsic02.png)

Quantification of error:
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Extrinsic03errors.png)

## Pictograms describing of the maneuvers of the dataset
The pictures below are a top view representation of the intersection layout and the red arrows describes the trajectory of the target car when it moves. The number of each arrow represents the scenario.
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Toy%20scenarios.jpg)

For example, the maneuver called "toy07" describe a trajectory as indicated by the arrow 7. 
Below are showed the results of the 6DoF obtained from the satellite marker. Note that the top trail belongs to "toy07" while the inferior trail corresponds to the "etalon" of the satellite marker method.

![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Combined%20intrinsec.png)

## Detail of the three orientations of the satellite marker
The next images present the location of the satellite marker over the target car. This information is relevant for the ground truth utilization, anyway in order to obtain the heading angle of the vehicle, it is only necessary to see the rotational component about the vertical axis (Y axis).

![](https://github.com/GusRep/HeadingAngleDataset/blob/master/ToyDimensions.png)
 


>
> Additional information can be found in the publication presented at the 10th International Conference on Machine Vision (ICMV2017 | November 13-15, 2017 | Vienna, Austria).
>
> Title: First stereo video dataset with ground truth for remote car pose estimation using satellite markers.
>

## Real cases... COMING SOON !
We are working in a field test campaign including two instrumented vehicles and accurate geo-localization systems (4cm of accuracy). The DGPS (yellow antennas) data is used only for validation purposes of the ground truth generated with the satellite marker method.
However, the complexity of the implementation in real cases will make more limited the number the PTW crash accident scenarios to emulate with respect to the cases implemented with the scale model.
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Panda.png)