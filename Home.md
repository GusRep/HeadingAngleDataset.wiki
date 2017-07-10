>
> Aditional information can be found in the publication presented at the 10th International Conference on Machine Vision (ICMV2017 | November 13-15, 2017 | Vienna, Austria).
>
> Title: Ground truth generation on stereo video by using satellite markers. Application for the creation of the first dataset for remote estimation of car pose in the PTW crash context.
>

## Welcome to the first Heading Angle Dataset for PTW (Powered Two-Wheeler) safety !

The acronym PTWs is used to describe the set of vehicles constituted for:
* electric bicycles or pedelecs
* mofas and mopeds
* scooters
* motorcycles
* tilting vehicles
 
This stereo video dataset contains ground truth information. The ground truth allows to assess computer vision or machine vision algorithms against the 6 DoF orientation information of the scene. 


## Conceptual explanation of the contents of the dataset
In the next pictures is showed a representative example ussing the "satellite marker" method. After that, an accurate tridimentional localization of the marker on the top of the car (checkerboard) provides ground truth regarding to the car pose.

![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Idea.png)

Detection of the satellite marker in a single frame of a video stereo sequence.
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Toy%20panel%20orientation.png)


Remark: all the videos provided in the dataset are rectified.

The number displayed within the 3D pose of the marker corresponds to the frame number in the stereo video sequence. 
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Extrinsic01.png)
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Extrinsic02.png)

Quantification of error:
![](https://github.com/GusRep/HeadingAngleDataset/blob/master/Extrinsic03errors.png)
