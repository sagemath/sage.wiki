Current development cycle (2023)

## Graphics

### Camera positioning for 3D graphics

Now the camera is positioned such that the line from the camera to the center of the bounding sphere of the 3D graphics objects makes an angle of 60 degrees with x-axis and an angle of 30 degrees with z-axis and the field of view of the camera looking at the center has an angle of 45 degrees. Thus 3D graphics does not get out of the bounding box while you rotate it, anymore! [#34822](https://github.com/sagemath/sage/issues/34822) 

Test it with
```py
var('x,y,z')
implicit_plot3d((sqrt(x*x+y*y)-3)^2 + z*z - 1, (x,-4,4), (y,-4,4), (z,-1,1))
```

## Package upgrades

GAP has been upgraded to 4.12.2. [#35093](https://github.com/sagemath/sage/pull/35093)

SciPy has been upgraded from 1.9.x to 1.10.1. [#35082](https://github.com/sagemath/sage/pull/35082)

polymake has been upgraded to 4.9. [#35085](https://github.com/sagemath/sage/pull/35085)

For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_develop


## Availability of Sage 10.0 and installation help

The first beta of the Sage 10.0 development cycle, 10.0.beta0, was released on 2023-02-12. 
The current beta is 10.0.beta5, released on 2023-03-19.

### Sources

The Sage source code is available in the [sage git repository](https://github.com/sagemath/sage/tree/develop).


## More details

* [Github issues/PRs with milestone 10.0](https://github.com/sagemath/sage/milestone/152?closed=1)

* [Diff from 9.8](https://github.com/sagemath/sage/compare/9.8...develop#files_bucket)
