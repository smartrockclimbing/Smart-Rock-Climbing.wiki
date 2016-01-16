#### Caleb (1/16/2016)
```
Laser distance measurement - Could make it possible to do measurements outside.
http://www.transcat.com/media/pdf/cordex-laser-distance-meters.pdf
Could you use some form of sensor attached to part of the rope, this could measure the distance that the rope has travelled?
```

#### Connor (1/15/2016)
```
Dead reckoning:
	- find current position based off previous one
	- HARD: must integrate acceleration twice
		- gets rid of some of the noise (good!)
		- adds WAY too much drift; on the order of meters/s (bad!)
	- this was the motivation for GPS in the first place
Kalman filter:
	- use multiple sensors to control noise and inaccuracies
	- two phases
		- predict: use sensor data to get precise info (but has inaccuracy due to drift)
		- update: use known data (ex. GPS) to bound inaccuracy
Solution:
	- sensors simply aren't enough
	- we need a known/fixed measurement to limit drift
		- keep a sensor at top/bottom of climb
	- technology
		- GPS
		- iBeacons?
		- Bluetooth
		- RF
		- camera
	- most of these break if line of sight is broken
Questions:
	- do compass/barometer measurements help?
Google Tech Talk
	https://www.youtube.com/watch?v=C7JQ7Rpwn2k
Text explanation
	http://www.chrobotics.com/library/accel-position-velocity
Dead reckoning
	https://en.wikipedia.org/wiki/Dead_reckoning
Kalman filter
	https://en.wikipedia.org/wiki/Kalman_filter
```