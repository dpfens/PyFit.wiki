# Models

##Submodules
### Aerobic

#### Riegel(double t1, double d1)
A class for making predictions based on the **Riegel model** for predicting endurance performances between 3.5 minutes and 230 minutes. Riegel's analysis involved walking, running, and swimming.

The model can accept any unit for time (t1 & t2) and distance (d1 and d2), so long as the units are consistently used.  For example, if `t1` is specified in minutes, `d2` is specified in `km`, and `predictTime` is called with `d2` specified in `km`, then the return value will be in minutes because that is what was specified in `t1`.

Riegel, P. S. (August 1977). "Time Predicting". Runner's World Magazine.
Riegel, Peter S. (May–June 1981). "Athletic Records and Human Endurance". American Scientist. 69: 285–290.

##### distance(double t2)
Predict the distance traversed in a given period of time (t2) based on the time (t1) and distance (d2) used in the class constructor

##### time(double d2)
Predict the time to travel a given distance (d2) based on the time (t1) and distance (d2) used in the class constructor

#### Cameron(double d1, double t1)
A class for making predictions based on the **Cameron model** for predicting endurance performances between 400m and 50 miles.  The model is based on non-linear regression model from top times in the U.S. and in the world in 1998.

Time (t1) should be specified in seconds
While distance values in the initial regression model were required to be in miles, this implementation takes meters(m) as the input unit for distance.

[source](http://www.cs.uml.edu/~phoffman/cammod.html)

##### time(double d2)
Predict the time to travel a given distance (d2) based on the time (t1) and distance (d2) used in the class constructor.  Returns

As in the constructor, distance (d2) must be specified in miles
Returns time (t2) in seconds

#### VV(double d1, double t1)
A class for making predictions using the **Vickers & Vertosick model** for predicting endurance performances at the marathon distance in recreational runners.  The Vickers & Vertosick model uses average weekly training mileage and previous race times to calculate a predicted time.

d1 in meters
t1 in seconds

##### time(double mileage, double d2=42195.0)
The single-race model for calculating a predicted time for a given distance.  Distance defaults to the marathon if a distance is not provided.
Returns time in seconds

Average weekly mileage in miles
d2 in meters

##### time2(double mileage, double d2, double t2, double distance=42195.0)
The two-race model for calculating a predicted time for a given distance.  Distance defaults to the marathon if a distance is not provided.
Returns time in seconds

Average weekly mileage in miles
d2 in meters
t2 in seconds
distance in meters

Vickers, Andrew J., and Emily A. Vertosick. "An Empirical Study of Race times in Recreational Endurance Runners." BMC Sports Science, Medicine and Rehabilitation 8.1 (2016): n. pag. NCBI. Web. 1 Dec. 2016. <[https://www.ncbi.nlm.nih.gov/pubmed/27570626](https://www.ncbi.nlm.nih.gov/pubmed/27570626)>.
