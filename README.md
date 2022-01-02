![header](https://capsule-render.vercel.app/api?type=rect&color=timeGradient&text=AGV%20SENSOR%20FUSION&fontSize=20)

## <div align=left>REPO INFO</div>  
- Sensor Fusion with GPS, IMU with tightly-coupled method. Algorithm is performed with GTSAM 4.x and IMU Pre-integration.  


## <div align=left>REPO CONFIG</div>  
#### GPS-IMU
* Main GPS-IMU Package for Sensor Fusion

## <div align=left>REQUIREMENT</div>  
#### GTSAM  
Georgia-Tech Smoothing and Mapping  
https://github.com/borglab/gtsam  


## <div align=left>REPO USE</div> 
<pre>cd catkin_ws/  
git clone https://github.com/iismn/AGV-SENSOR-FUSION
cd .. && catkin_make</pre>

## <div align=left>ADD INFO</div>
#### TEST SENSOR 
- Xsense MTI-30 AHRS IMU / 300Hz
- Ublox M8P RTK-GPS / 10Hz
