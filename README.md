![header](https://capsule-render.vercel.app/api?type=rect&color=timeGradient&text=AGV%20SENSOR%20FUSION&fontSize=20)

## <div align=left>:heavy_plus_sign:REPO INFO</div>  
- KAIST IRiS Lab. Autonomous Vehicle "PHAROS" 
- SENSOR FUSION / IMU+GPS (Tightly-Coupled)

## <div align=left>:heavy_plus_sign:REPO CONFIG</div>  
#### PHAROS/MSG  
* ROS based VEHICLE COM MSG   
#### SENSOR IMU  
* ebimu driver      : EB-IMU V5 9-DoF Low-Cost IMU SENSOR  
* xsense ros driver : XSENSE MTI-30 9-DOF AHRS IMU SENSOR  
#### SENSOR LiDAR  
* MATLAB : MATLAB SUB SCRIPT
* RGB LiDAR : FUSING LiDAR + RGB VISION  
* VELODYNE LiDAR : Velodyne VLP 16 Package with 3 LiDAR  
#### SENSOR TF  
* ROS TF : Transformation between Sensors  
#### SENSOR VISION
* blckfly S FLIR : FLIR BlackFly S USB STEREO VISION  
* Camera_umd     : UVC CAMERA for Logitech BRIO 4K 


## <div align=left>:heavy_plus_sign:REPO USE</div> 
<pre>cd catkin_ws/  
git clone https://github.com/iismn/AGV-SENSOR-FUSION
cd .. && catkin_make</pre>

## <div align=left>:heavy_plus_sign:ADD INFO</div>
#### TEST SENSOR 
- Xsense MTI-30 AHRS IMU / 300Hz
- Ublox M8P RTK-GPS / 10Hz
