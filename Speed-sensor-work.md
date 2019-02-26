Our wheel lenght is 40.84 cm (distance covered by the wheel in 1 revolution).
This tells us that the wheel radius will be 0.0644, as defined by: distance = 2*pi*r
Having this in mind, we used a cheap A3144 Hall effect switch and a small magnet attached to the car's transmission (rear crankshaft. Front crankshaft rotates at the same speed). We decided not to use an in-wheel sensor, as we would have imprecise speed values when the car is turning, depending on wheel differential speed.
We also managed to put the speed sensor code in the same Arduino nano in which the compass code is, so we didn't have to get another Arduino. Thankfully, there was enough dynamic memory on the Arduino (95% of memory used).
By attaching an interrupt to pin 2 of the Arduino and using SimpleTimer library, we can count how much time the crankshaft takes to do 1 revolution. This gives angular velocity of the crankshaft (1 revoluion/X seconds).
We also needed to know what is the final ratio between crankshaft turns and actual wheel turns, and we found it to be around 2.75 revolutions on the crankshaft to make the wheels turn 1 revolution.
Finally, we can approximate the car's linear speed by using this formula:

Speed = ((2*PI*0.0644/X seconds)2.75)
X seconds is given by the interrupt code.
To allow for low speeds readings, there is a problem. If the code needs an interrupt execution, that means that if the car is going very slowly, we won't have any speed reading until the magnet passes again near the sensor. For that reason, we have to choose a compromise. If the sensor doesn't raise the interrupt routine passed x seconds, then the speed is considered to be 0. The speed's value between the last interrupt and the x seconds mark will be the last one known.
The x seconds mark is yet to be determined for our car. For now, it is 5 seconds (too much). We have the luck of having the sensor on the crankshaft, that rotates very often even at low speeds so we have constant readings.