22, 24th October 2018------------------------------------------------

As we mentioned in another wiki page, we were developing the waypoint navigation. As the car could reach a nearby point very well, we made a simple script that takes an exported path from Google Earth (.kml file which contains the coordinates of the path´s points) and goes to each point of it (waypoint_processor.py). It worked very well in our test area, but in another places the car drifted a lot, so we will check the magnetometer´s calibration once again.

Because it will be very useful for us for debugging purposes, we also made a script that takes fixes from the GPS while the car is running the waypoint_processor.py and appends them all in another .kml file (car_real_path.kml). For this to work, first we drag and drop the network_link.kml file. The network link is linked to the car_real_path.kml file. This means that, by appending new coordinates on the car_real_path.kml file while the car is running the waypoint_processor.py script, Google Earth will automatically draw all the coordinates that the car goes through during the path. This will help us compare the ideal path that we gave the car for it to go vs the actual path that the car is doing. In short:

-Importing the network_link.kml file into Google Earth will set it up to display the car´s path during waypoint_processor execution.

-waypoint_processor.py takes a previously exported path from Google Earth (.kml file) as input and runs navigation.py for each point of the path. Finishes when all the points have been cleared.

-car_path_logger is ran when waypoint_processor starts. This node will take the car_real_path.kml file and append GPS fixes received during waypoint_processor execution. It will write them on the car_real_path.kml file. As this file is linked with network_link.kml, Google Earth will show in real time where the car has been.