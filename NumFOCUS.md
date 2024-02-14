# Application for NumFOCUS affiliation of SageMath

[sage-devel post Jan 13, 2024](https://groups.google.com/g/sage-devel/c/kygNe70f3x0) with draft application, links to previous discussions.

Next target date: Apr 15, 2024

## Integration with the existing ecosystem of NumFOCUS tools

### Integration with [NumFOCUS Sponsored Projects](https://numfocus.org/sponsored-projects)

The sponsored projects IPython, Jupyter, Matplotlib, NetworkX, NumPy, SciPy, SymPy are dependencies of SageMath. Additionally, volunteers maintain conda-forge packaging of SageMath.

[IPython](https://numfocus.org/project/ipython) and [Project Jupyter](https://numfocus.org/project/project-jupyter) are essential dependencies of SageMath:
- TODO shared history
- https://github.com/ipython/ipython/blob/main/.github/workflows/downstream.yml


### Integration with [NumFOCUS Affiliated Projects](https://numfocus.org/sponsored-projects/affiliated-projects)

The affiliated projects CVXPY, Cython, igraph are dependencies of SageMath.

[Cython](https://cython.org/) is an essential dependency of SageMath:
- The Sage library contains over 500 Cython modules.
- TODO shared history
- Sage switched to the Cython 3.0 series in [Sage 10.2, released December 2023](https://github.com/sagemath/sage/wiki/Sage-10.2-Release-Tour#python--cython). 


Possible integration with [Spack](https://spack.io/), package manager for HPC systems:
- This could improve the reach of SageMath to use on HPC systems, although viable alternatives such as conda-forge exist.
- Using [Spack Packages](https://packages.spack.io/) as an upstream for SageMath's dependencies:
  - Add system package information files `SAGE_ROOT/build/pkgs/*/distros/spack.txt`
  - Add portability tests for building in Spack environments, e.g. based on [`spack containerize`](https://spack.readthedocs.io/en/latest/containers.html#generating-recipes-for-docker-and-singularity)
- Downstream packaging of SageMath in Spack Packages: Various dependencies of SageMath already exist but are not up to date (e.g. [gmp](https://packages.spack.io/package.html?name=gmp), [suite-sparse](https://packages.spack.io/package.html?name=suite-sparse)) and are marked as "looking for a maintainer".
 
# Additional requirements for Sponsored Project status

## Project governance


### TODO: Describe the Maintainers role: Duties, privileges, appointment procedure

- Duty (daily): Approve [workflow runs for PRs by new contributors that are waiting for approval](https://github.com/sagemath/sage/actions?query=is%3Aaction_required++)
- Duty (weekly): Assign [closed issues, merged PRs without release milestone](https://github.com/sagemath/sage/issues?q=is%3Aissue+is%3Aclosed+no%3Amilestone+) to the current milestone
- Duty (weekly): Monitor the workflows [CI Linux](https://github.com/sagemath/sage/actions/workflows/ci-linux.yml) (default), [push to Docker Hub](https://github.com/sagemath/sage/actions/workflows/push_to_docker_hub.yml), [publish to GH Releases and PyPI](https://github.com/sagemath/sage/actions/workflows/dist.yml); hot-fix and restart if necessary
- Duty (weekly): Monitor the long-running CI workflows of development releases (check for broken portability)
- Duty (monthly): Monitor the long-running CI workflows of development releases (check for broken optional packages)
- Duty (monthly): Organize preparation of [Release Tours](https://wiki.sagemath.org/ReleaseTours)

### TODO: Document governance of other projects hosted on https://github.com/sagemath/


