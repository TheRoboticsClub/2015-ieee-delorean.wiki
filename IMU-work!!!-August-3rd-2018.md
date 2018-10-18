August 3rd, 2018-------------------------------------------------------------------------------------------------

As commented in the GPS work page, we decided to use an IMU, in order to obtain trusty information about heading of the vehicle. Roll and pitch are also obtained, but as this is a car-like vehicle, we don find them useful yet for our project.

the IMU we decided to use is very cheap and simple to use. It´s a board that combine 2 sensors: 

-L3GD20 3 axis Gyroscope
-LSM303D Accelerometer/Magnetometer

With this 2 sensors and the use of the useful Adafruit Arduino libraries, we wrote a simple code that fuses data to get pitch, roll and heading.

libraries used:
<Adafruit_Sensor.h>
<Adafruit_LSM303_U.h>
<Adafruit_9DOF.h>
<Adafruit_L3GD20_U.h>

you can google each library and install them manually, or you can just use the library manager in Arduino and search for this:
Adafruit L3GD20
Adafruit LSM303DLHC
Adafruit Unified Sensor

If you look at the code (imu_publisher.ino) you can see that we are not exactly using the ideal sensor_msgs/Imu ROS message. This is due to memory limitations on the Arduino Mino that we use for the project (nowadays, we use one for the steering servo and the esc control and another one for the imu). When we compile the code, the IMU libraries and code needs about 24% of the of the Global Variables dynamic memory. If we add the ROS code and the imu messages definiton, it takes more that 100% memory. This means that we can´t use the sensor_msgs. To solve this problem, we used a Vector3 geometry message to publish pitch, roll and heading. We will keep investigating on this, as we think declaring ROS messages as local variables somewhere, could make the sensor_msg fit in our code.

For now, we will make another intermediate node running in the Pi3, which will take the Vector3 message from the arduino and transform it into a proper sensor_msgs/Imu message.

October 1st, 2018--------------------------------------------------------------------------------------------------------

The navigation node is still under development. Today, it was the first time that we tested the node. After fixing some syntax errors in the node, we plugged in an Arduino Uno with the 9dof IMU. With the orientation information from the IMU (compass) sensor and the information from the GPS sensor, we tried to see if the car would calculate the distance and steering angle correctly. We discovered that this didn't happen because the information from the compass was incorrect. Interestingly, when we took the sensor and put it away from all the other electronics, the readings were correct. Because of this, we deduced that some kind of electromagnetic interferences were happening. This is due to the proximity of the sensor to other sensors like the GPS, the Raspberry Pi, the dc to dc converters that have large coils, etc. All of this generate electromagnetic interferences that mess up with the magnetic sensor. To solve this, we need to mount the sensor far away from the other electronics. We thought about using the old Raspberry pi camera mount, as we are not using it right now.

October 4th, 2018. Compass calibration!--------------------------------------------------------------------------------------------------------

After a day of experimenting with the navigation node, we discovered that the readings from the lsm303dhlc sensor (compass) were not very precise. Sometimes, the drift between a real compass and the sensor was up to 30 degrees in some cases. This made the navigation impossible. The car actually went well, it steered and tried to reach the point it wanted to reach, but obviously it couldn't because the point it was trying to reach wasn't correct. After some research, we discovered how we could calibrate the values from the sensor, thanks to this post in the Arduino Forums:
[Arduino Post](https://forum.arduino.cc/index.php?topic=265541.0)

In short, there is 2 sketches for the calibration and 1 for the test. We also needed a program called Magneto.
[Magneto](https://sites.google.com/site/sailboatinstruments1/home)

The procedure works like this:

1-Upload the calibration_1.ino sketch, open serial monitor and move the sensor for a few minutes, in all directions.
After a while, disconnect the Arduino and copy all the values from the serial monitor and paste them in a txt file.
Open Magneto and in the first box, type the total field number in nanoteslas. You Can get this value from here:
[Total field value](https://www.ngdc.noaa.gov/geomag-web/#igrfwmm)
Then, browse and select the txt file you created with the open button. Click calibrate and you should see 2 areas: combined bias and correction for combined scale misalignments.

2-Upload the calibration_2.ino sketch. In the sketch, you will see a piece of code like this:

`Xm_off = compass.m.x*(100000.0/1100.0) - 480.114283; //X-axis combined bias`

`Ym_off = compass.m.y*(100000.0/1100.0) + 21897.416021; //Y-axis combined bias (Default: substracting bias)`

`Zm_off = compass.m.z*(100000.0/980.0 ) - 441.391554; //Z-axis combined bias`

This is an example. You have to replace the 3 values at the right side with your own values obtained with magneto.

In this 3 lines, the values are by default substracted. So, if you have a positive x bias, it would end up like
(- 480.114283). If you have negative bias, it should be like this + 21897.416021 (substitute the values with your values obtained with magneto).

`Xm_cal =  0.004133*Xm_off + 0.000018*Ym_off + 0.000006*Zm_off; //X-axis correction for combined scale factors (Default: positive factors)`

`Ym_cal =  0.000018*Xm_off + 0.004180*Ym_off  -0.000107*Zm_off; //Y-axis correction for combined scale factors`

`Zm_cal = 0.000006*Xm_off - 0.000107*Ym_off + 0.004599*Zm_off; //Z-axis correction for combined scale factors`

Same as before. Replace the 0.0... values with your own values obtained with magneto.

In this 3 lines, the default values are positive, so if you have negative values, replace the corresponding sign with - instead of +.

After you do this, save the sketch, upload the code to your Arduino and open serial monitor. Move Around the sensor like you did before and disconnect the Arduino. Copy the values to another txt file, open Magneto, put the total field value, and this time load the new txt file and click calibrate. This time, the 3 bias should be less than before (ideal is 0). Sometimes, if you follow this procedure you will get better or worse calibration results. Try a few time until you get nice values.

3-Once you do 1 and 2, open the calibrated_compass.ino sketch and change the calibration values with your own values, like this:

`...`

`// Magnetometer calibration`

`Xm_off = compass.m.x*(100000.0/1100.0) - 480.114283; //X-axis combined bias (Non calibrated data - bias)`

`Ym_off = compass.m.y*(100000.0/1100.0) + 21897.416021; //Y-axis combined bias (Default: substracting bias)`

`Zm_off = compass.m.z*(100000.0/980.0 ) - 441.391554; //Z-axis combined bias`

`Xm_cal =  0.004133*Xm_off + 0.000018*Ym_off + 0.000006*Zm_off; //X-axis correction for combined scale factors (Default: positive factors)`

`Ym_cal =  0.000018*Xm_off + 0.004180*Ym_off  -0.000107*Zm_off; //Y-axis correction for combined scale factors`

`Zm_cal =  0.000006*Xm_off - 0.000107*Ym_off + 0.004599*Zm_off; //Z-axis correction for combined scale factors`
`...`

Upload the code and open serial monitor. If you see the heading value, and compare it with a real compass, you should see accurate results. We managed to get 2 or 3 degrees error, which is pretty nice.


18, October 2018---------------------------------------------------------------------------------------------------------

Firsts tests of navigation node were successful and the IMU magnetometer's accuracy was good enough. We still have to calibrate the accelerometer to have a truly compensated compass. Not a priority for now.
