October 18th, 2018----------------------------------------------------------------------
We are happy to announce that a very important part of the project is going very well.
Today, we were ready to test the last code that we wrote, which was the navigation.py node. This node had to take the data from the IMU's magnetometer, the car's current GPS coordinates and the goal coordinates to go. For our surprise, it did work very well!
We gave the node the goal coordinates and the car just went there, correcting it's steering according to the calculated heading from the car to the point. It was very satisfying, as we have been working hard lately to get this working.
Having said that, there is a lot more to do from now on. We want to make the car go through a series of waypoints, as it would make the navigation precision better. Our data combination can give us okay precision for short distances, like 50, 60 meters, but it sure will drift if we tell the car just to go to a far location. When we have all of this made better and the way we want it to be, we will move on to obstacle detection and avoidance, which probably will be one of the final stages of the project. Here is a video to show how the car returns to the home position.

[GPS navigation test video](https://www.youtube.com/watch?v=GNcCha_6Mv4)

![Car Current State Image](https://github.com/TheRoboticsClub/2015-ieee-delorean/blob/master/Project_Media/20181019_094615.jpg)