The import fails? ([#179](https://github.com/alicevision/meshroom/issues/179)/[#287](https://github.com/alicevision/meshroom/issues/287)) You can add your own Camera and Sensor by adding a new line to the camerasensor.db located in ..\Meshroom-2018.1.0\aliceVision\share\aliceVision\ (you can use notepad++)

The format is:
CameraMaker;CameraModel;SensorWidth(mm)

Example:
You have a Canon Digital IXUS 100.
Look up your camera model. Most models can be found in this database:
[https://www.digicamdb.com](https://www.digicamdb.com) or [devicespecifications.com](https://www.devicespecifications.com).
You can find the camera sensor of your mobile phone by using an device info app or searching the web.

If you have your Sensor in Inches, you can look up the **width** from the following table:
[https://www.digicamdb.com/sensor-sizes/](https://www.digicamdb.com/sensor-sizes/)

Canon Digital IXUS 100 Sensor:  1/2.3" (~**6.16** x 4.62mm)

Insert the following line to the database:
_Canon;Canon Digital IXUS 100;6.16_
(Camera maker and model should match your EXIF data)


Note: The sensordatabase.db is a fork of https://github.com/openMVG/CameraSensorSizeDatabase
How to contribute: https://github.com/openMVG/CameraSensorSizeDatabase/wiki