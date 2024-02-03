# Application for NumFOCUS affiliation of SageMath

[sage-devel post Jan 13, 2024](https://groups.google.com/g/sage-devel/c/kygNe70f3x0) with draft application, links to previous discussions.

Next target date: Apr 15, 2024

## Integration with the existing ecosystem of NumFOCUS tools

### [NumFOCUS Sponsored Projects](https://numfocus.org/sponsored-projects)

The sponsored projects IPython, Jupyter, Matplotlib, NetworkX, NumPy, SciPy, SymPy are dependencies of SageMath. Additionally, volunteers maintain conda-forge packaging of SageMath.


### [NumFOCUS Affiliated Projects](https://numfocus.org/sponsored-projects/affiliated-projects)

The affiliated projects CVXPY, Cython, igraph are dependencies of SageMath.


[Spack](https://spack.io/), package manager for HPC systems:
- Integration with Spack could improve the reach of SageMath to use on HPC systems, although viable alternatives such as conda-forge exist.
- Using [Spack Packages](https://packages.spack.io/) as an upstream for SageMath's dependencies:
  - Add system package information files `SAGE_ROOT/build/pkgs/*/distros/spack.txt`
  - Add portability tests for building in Spack environments, e.g. based on [`spack containerize`](https://spack.readthedocs.io/en/latest/containers.html#generating-recipes-for-docker-and-singularity)
- Downstream packaging of SageMath in [Spack Packages]: Various dependencies of SageMath already exist in Spack Packages, but are not up to date (e.g. [gmp](https://packages.spack.io/package.html?name=gmp), [suite-sparse](https://packages.spack.io/package.html?name=suite-sparse) and are marked as "looking for a maintainer".
 
# Additional requirements for Sponsored Project status

TBD
