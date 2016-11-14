# Models

##Submodules
### Aerobic

#### Riegel(float t1, float d1)
A class for making predictions based on the **Riegel model** for predicting endurance performances between 3.5 minutes and 230 minutes. Riegel's analysis involved walking, running, and swimming.

The model can accept any unit for time (t1 & t2) and distance (d1 and d2), so long as the units are consistently used.  For example, if `t1` is specified in minutes, `d2` is specified in `km`, and `predictTime` is called with `d2` specified in `km`, then the return value will be in minutes because that is what was specified in `t1`.

Riegel, P. S. (August 1977). "Time Predicting". Runner's World Magazine.
Riegel, Peter S. (May–June 1981). "Athletic Records and Human Endurance". American Scientist. 69: 285–290.

##### distance(float t2)
Predict the distance traversed in a given period of time (t2) based on the time (t1) and distance (d2) used in the class constructor

##### time(float d2)
Predict the time to travel a given distance (d2) based on the time (t1) and distance (d2) used in the class constructor

#### Cameron(float t1, float d1)
A class for making predictions based on the **Cameron model** for predicting endurance performances between 400m and 50 miles.  The model is based on non-linear regression model from top times in the U.S. and in the world in 1998.

Time (t1) should be specified in seconds
While distance values in the initial regression model were required to be in miles, this implementation takes meters(m) as the input unit for distance.

[source](http://www.cs.uml.edu/~phoffman/cammod.html)

##### time(float d2)
Predict the time to travel a given distance (d2) based on the time (t1) and distance (d2) used in the class constructor.  Returns

As in the constructor, distance (d2) must be specified in miles
Returns time (t2) in seconds
