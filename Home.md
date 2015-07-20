# Celestial Mechanics Toolkit
Celestial Mechanics Toolkit is a set of components that allow you to set up realistic orbital simulations quickly and easily. This is not a physics simulation, so you never need to worry about your systems spiraling out of control. The toolkit is also set up to accept real-world astronomical data, to create simulations of existing orbital systems.

# Orbital Properties
An orbit is defined by 7 essential properties:

- Eccentricity
- Perihelion
- Longitude of the Ascending Node (Longitude)
- Inclination
- Argument of the Periapsis (Argument)
- Mean Anomaly
- Period

## Eccentricity
Orbits are always in the shape of a conic section, meaning they either circular, elliptical, parabolic, or hyperbolic. The eccentricity is a value which indicates how much the shape deviates from a circle. Eccentricities fall into 4 ranges:

- [0]: Circular
- (0,1): Elliptical
- [1]: Parabolic
- (1, Infinity): Hyperbolic

In an elliptical orbit, a higher eccentricity results in a more elongated orbit. In a hyperbolic orbit, a higher eccentricity results in a wider orbit.

Eccentricity values that are close to 1, such as .999 or 1.001, may cause errors when calculating orbital position. These orbits are so distorted that the system has trouble finding accurate values. The system will always notify the user when this occurs, outputting an error message to the console.

## Perihelion
The perihelion is the closest point in the orbit. This property defines the closest distance between the orbital body and its focus. In a circular orbit, this is simply the radius, and in a parabolic or hyperbolic orbit, this is the focal length.

## Longitude, Inclination, and Argument
Together, these properties define how the orbit is rotated in 3d space. The longitude rotates the orbit about the parent y-axis, the inclination rotates about the local x-axis, and the argument rotates around the local y-axis. Using these three rotations, the orbit can be oriented in any direction.

--Include image--

## Mean Anomaly
This property defines the mean anomaly for the orbital body when the simulation starts or is reset.

In astrophysics, the anomaly is an angle between the perihelion, the focus, and the orbital body. When the orbital body is at the perihelion, the anomaly is 0deg, and when it is at the aphelion (the opposite of the perihelion), the anomaly is 180deg. Because an orbital body moves faster when it is closer to the focus, the anomaly does not always change at the same rate. 

Astrophysicists have split the anomaly into three different types: mean anomaly, eccentric anomaly, and true anomaly. The mean anomaly changes at a constant rate, from 0deg to 360deg. This mean anomaly is then used to compute the eccentric anomaly, which accounts for the eccentricity of the orbit. This eccentric anomaly is then used to calculate the true anomaly, which is the actual angle between the orbital body and the perihelion. Therefore, a mean anomaly of 90deg will not always be at a right angle, but a true anomaly of 90deg will. For circular orbits, the mean anomaly is equal to the true anomaly.

Calculating the eccentric anomaly is a complicated process, since the algorithm involves iterating several times before a value is found. For very eccentric orbits, this iteration can take far too long, which is why the system may not be able to find a reasonable values for very distorted orbits. In these cases, the user should either pick values for a less distorted orbit (further from 1), or adjust the algorithm to allow more iterations before returning a value.

## Period
The orbital period is the amount of time for the orbital body to complete one orbit. In a parabolic or hyperbolic orbit, this is instead the amount of time to move between the lower and upper limits.