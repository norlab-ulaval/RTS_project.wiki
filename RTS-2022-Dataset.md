# Description of the RTS 2022 Dataset

<p align="center">
  <img src="https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Datasets/RTS-2022-Dataset/20220314/IMG_20220314_113829_min.jpg" width="600"/>
</p>

This page gives a description about the RTS 2022 Dataset. The following table describes the deployment done with some characteristics which are the prism data distance collected, the type of calibration evaluated, the robotic platform used and the environmnent where the experiments were done.

## Deployments done

### Table of deployments

|Deployment|Number of experiments|Distance [km]|Two-points resection|Number of static GCPs|Dynamic GCPs calibration|Inter-prism calibration|Robot|Environment|
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 24/02/2022 |1| 1.54|:x:|8|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 07/03/2022 |1|0.97|:x:|8|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 12/03/2022 |1|2.03|:x:|8|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 14/03/2022 |1|1.98|:x:|8|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 16/03/2022 |1|1.24|:x:|20|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 31/03/2022 |2|   |:x:|10|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 24/04/2022 |2|  |:x:|12-20|:x:|:heavy_check_mark:|Warthog|Forest|
| 05/05/2022 |2|   |:x:|12|:x:|:heavy_check_mark:|HD2|Tunnel|
| 13/05/2022 |6|   |:x:|12-15|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 23/05/2022 |4|   |:x:|12|:x:|:heavy_check_mark:|HD2|Tunnel|
| 25/05/2022 |2|   |:x:|12|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 22/06/2022 |2|   |:x:|10|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 30/06/2022 |2|   |:heavy_check_mark:|38|:x:|:heavy_check_mark:|Warthog|Outdoor campus|
| 11/07/2022 |2|   |:heavy_check_mark:|40|:heavy_check_mark:|:heavy_check_mark:|Warthog |Outdoor campus|
| 15/07/2022 |4|   |:heavy_check_mark:|10|:heavy_check_mark:|:x:|Warthog |Outdoor campus|
| 17/07/2022 |5|   |:x:|15|:heavy_check_mark:|:heavy_check_mark:|HD2|Tunnel|
| 10/09/2022 |9|   |:x:|85|:heavy_check_mark:|:heavy_check_mark:|HD2|Tunnel|

### Notes on deployments

1. Deployment of 07/03/22 was done under a freezing rain weather.
2. Deployment of 12/03/22 was done under a snowy weather. Accuracy may have been affected because of the snow reflections.
3. Deployment of 31/03/22 was partially done in an area with trees (first experiment). Accuracy may have been affected because of the occlusions.
4. Deployment of 24/04/22 was done in a forest environment. Due to the high level of snow on the ground, it was not possible to place the RTS on a stable surface. The levelling was not correct and differ by more than 2mm between the begin and the end of the experiment. The second experiment done in the forest was during the night on a hilly ground. Due to the difference of altitude of the path used, prisms were not in direct line of view and few data were recorded.
5. Deployment of 13/05/22 was done during the day (experiments 1 to 3) and during the night (experiments 4 to 6). During the day, the temperatures were higher than 30 degrees Celsius. A difference of more than 10 degrees was observed between the setup time of the RTS and the gathering of the data. These difference of temperatures may have affected the accuracy of the measurements. We also noticed that the levelling was shifting to a wrong value during the experiments, probably because of this difference of temperatures. For the night experiments, temperatures were stable, and no incidents were noticed during the gathering of the data. Experiment 5 was done with very strong motion of the Warthog (high accelerations, speeds and rotation velocities).
6. Static GCPs were always taken at the beginning of a deployment. If many experiments were done in the same area, no new GCPs were taken, except when the time difference between two experiments was higher than 4h. 
7. GCPs were taken with one prism on the robot to speed up the time to gather the data.
8. 

## Pictures

Pictures of the different deployment are available :point_right: [here](https://github.com/norlab-ulaval/Norlab_wiki/tree/main/Datasets/RTS-2022-Dataset)

## Download dataset

The dataset can be downloaded :point_right: [here](http://norlab.s3.valeria.science/Vaidis2022_dataset/Vaidis2022_dataset.zip?AWSAccessKeyId=H3XB5NQ8TRQ0XCHFG8CB&Expires=2269184931&Signature=JfN9%2F19LYGzulyhdmlT%2F%2B1jjw5I%3D) (zip file of 37.9GB)

## Rosbag data

The dataset was recorded with Melodic on ROS 1. Important topics are displays in the following tables for both robotic platform: 

### Relevant topics Warthog

|Name|Description|
|:---:|:---:|
|/theodolite_master/theodolite_correction_timestamp|Topic which records the time corrections between the master and the clients|
|/theodolite_master/theodolite_data|Topic which records each RTS data collected by the Raspberry Pi|
|/imu/data|Topic which records the imu data of the robot|
|/warthog_velocity_controller/odom|Topic which records the odometry of the robot|

### Relevant topics Marmotte

|Name|Description|
|:---:|:---:|
|/theodolite_master/theodolite_correction_timestamp|Topic which record the time corrections between the master and the clients|
|/theodolite_master/theodolite_data|Topic which records each RTS data collected by the Raspberry Pi|
|/MTI_imu/data|Topic which records the imu data of the robot|
|/odom|Topic which records the odometry of the robot|

