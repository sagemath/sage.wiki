Current development cycle (2023)

## Graphics

### Camera positioning for 3D graphics

Now the camera is positioned such that the line from the camera to the center of the bounding sphere of the 3D graphics objects makes an angle of 60 degrees with x-axis and an angle of 30 degrees with z-axis and the field of view of the camera looking at the center has an angle of 45 degrees. Thus 3D graphics does not get out of the bounding box while you rotate it, anymore! [#34822](https://github.com/sagemath/sage/issues/34822) 

Test it with
```py
var('x,y,z')
implicit_plot3d((sqrt(x*x+y*y)-3)^2 + z*z - 1, (x,-4,4), (y,-4,4), (z,-1,1))
```

## Linear programming and extensions

[CVXPY](https://www.cvxpy.org/) is an open source Python-embedded modeling language for [disciplined convex optimization](https://dcp.stanford.edu/) and extensions. It is under active development and includes well-maintained [interfaces to a wide range of solver backends](https://www.cvxpy.org/tutorial/advanced/index.html#choosing-a-solver). CVXPY also supports [differentiable programming](https://www.cvxpy.org/tutorial/advanced/index.html#sensitivity-analysis-and-gradients).

It is now available in Sage as the optional package `cvxpy`. There is a new backend (middle-end?) for the `MixedIntegerLinearProgram` class, activated using the keyword `solver="CVXPY"`. [#34251](https://github.com/sagemath/sage/issues/34251)

To have CVXPY use a specific solver backend, you can use the following keywords:
- `solver="CVXPY/CBC"`, to use [COIN-OR CBC](https://github.com/coin-or/Cbc) (this requires installation of the additional optional package `cylp`),
- `solver="CVXPY/ECOS"`, to use [ECOS](https://www.embotech.com/ECOS),
- `solver="CVXPY/OSQP"`, to use [OSQP](https://osqp.org/),
- `solver="CVXPY/SciPy/HiGHS"`, to use [HiGHS](https://highs.dev/),
- `solver="CVXPY/SCS"`, to use [SCS](http://github.com/cvxgrp/scs),
- similarly, to use [any other solver supported by CVXPY](https://www.cvxpy.org/tutorial/advanced/index.html#choosing-a-solver); see the [CVXPY installation guide](https://www.cvxpy.org/install/index.html).

When `cylp` is installed, the `MixedIntegerLinearProgram` backend `"CVXPY/CBC"` becomes the default, replacing `"GLPK"` (unless Gurobi or CPLEX are available via the optional packages `sage_numerical_backends_gurobi`, `sage_numerical_backends_cplex`, which take precedence).
This is a replacement for the similar functionality of the CBC backend provided by the optional package `sage_numerical_backend_coin`, which is going to be removed soon.

## Package upgrades

GAP has been upgraded to 4.12.2. [#35093](https://github.com/sagemath/sage/pull/35093)

SciPy has been upgraded from 1.9.x to 1.10.1 ([Release notes 1.10](https://docs.scipy.org/doc/scipy/release.1.10.0.html)). [#35082](https://github.com/sagemath/sage/pull/35082)

polymake has been upgraded to 4.9 ([Release notes 4.8](https://polymake.org/doku.php/news/release_4_8), [4.9](https://polymake.org/doku.php/news/release_4_9)). [#35085](https://github.com/sagemath/sage/pull/35085)

msolve has been upgraded to 0.4.9. [#35159](https://github.com/sagemath/sage/pull/35159)

Normaliz has been upgraded to 3.10.0. [#35140](https://github.com/sagemath/sage/pull/35140)

For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_develop


## Availability of Sage 10.0 and installation help

The first beta of the Sage 10.0 development cycle, 10.0.beta0, was released on 2023-02-12. 
The current beta is 10.0.beta7, released on 2023-04-01.

### Sources

The Sage source code is available in the [sage git repository](https://github.com/sagemath/sage/tree/develop).

### Known problems and workarounds

* If your system [openblas](https://doc.sagemath.org/html/en/reference/spkg/openblas.html#spkg-openblas) package is very new (0.3.22), then `scipy.linalg` and Sage are defective. Workaround: Use `./configure --without-system-openblas`. [#35371](https://github.com/sagemath/sage/pull/35371)

## More details

* [Github issues/PRs with milestone 10.0](https://github.com/sagemath/sage/milestone/152?closed=1)

* [Diff from 9.8](https://github.com/sagemath/sage/compare/9.8...develop#files_bucket)
