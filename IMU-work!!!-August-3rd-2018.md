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