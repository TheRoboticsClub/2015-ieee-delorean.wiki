October 18th, 2018----------------------------------------------------------------------
We are happy to announce that a very important part of the project is going very well.
Today, we were ready to test the last code that we wrote, which was the navigation.py node. This node had to take the data from the IMU's magnetometer, the car's current GPS coordinates and the goal coordinates to go. For our surprise, it did work very well!
We gave the node the goal coordinates and the car just went there, correcting it's steering according to the calculated heading from the car to the point. It was very satisfying, as we have been working hard lately to get this working.
Having said that, there is a lot more to do from now on. We want to make the car go through a series of waypoints, as it would make the navigation precision better. Our data combination can give us okay precision for short distances, like 50, 60 meters, but it sure will drift if we tell the car just to go to a far location. When we have all of this made better and the way we want it to be, we will move on to obstacle detection and avoidance, which probably will be one of the final stages of the project. Here is a video to show how the car returns to the home position.

[GPS navigation test video](https://www.youtube.com/watch?v=GNcCha_6Mv4)

![Car Current State Image](https://github.com/TheRoboticsClub/2015-ieee-delorean/blob/master/Project_Media/20181019_094615.jpg)

26th, October 2018------------------------------------------------------------------------------------------------------

Today, we tested in a very, big, open space, the waypoint_processor.py node. We planned a path on Google Earth and then told the car to make it's way through the points. As the car was running, we also started the car_path_logger.py node to later get the car's actual position. We were very pleased, as the path drawn by the car was very similar to the one planned. Photo here:

![Car Path](https://github.com/TheRoboticsClub/2015-ieee-delorean/blob/master/Project_Media/car_path.PNG)

One thing we noticed is, if we try to reach a very far point, the car will not go very straight. We think this is due to the uncalibrated steering of the car. Usually, RC controllers have a trimmer for you to adjust the steering, as physical differences between 2 similar cars may occur. We plan to solve this by having a parameter on the car_driver.py or the arduino code to adjust the steering.
