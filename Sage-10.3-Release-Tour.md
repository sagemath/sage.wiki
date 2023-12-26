Current development cycle (2023)

See https://github.com/sagemath/sage/wiki/Sage-10.2-Release-Tour for the release tour of Sage 10.2.

## JupyterLab, Notebook 7, IPython 8.18

JupyterLab is now a standard package. The Jupyter notebook has been upgraded to version 7.0.x, which is now based on JupyterLab technology. [#36129](https://github.com/sagemath/sage/pull/36129)

IPython has been upgraded from 8.6 to 8.18.x ([changelog](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#ipython-8-17-8-17-1)). Highlights include [improved auto-suggestions](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#ipython-8-9-0). Sage developers may be interested in the API for [dynamic documentation dispatch](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#dynamic-documentation-dispatch) and [support for PEP-678 Exception Notes](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#support-for-pep-678-exception-notes) [#36129](https://github.com/sagemath/sage/pull/36129), [#36823](https://github.com/sagemath/sage/pull/36823)

## Geometry

Cythonize LatticePolytope.normal_form(algorithm='palp_native'), change to default, add as a Polyhedron method] https://github.com/sagemath/sage/pull/36031



## New developer tools

### `sage -fixdistributions`

https://github.com/sagemath/sage/pull/36135

### Customizing GH Actions workflows in forked repositories

https://github.com/sagemath/sage/pull/36686


## Package upgrades and configuration changes

FLINT 3 https://github.com/sagemath/sage/pull/35848, https://github.com/sagemath/sage/pull/36901, https://github.com/sagemath/sage/pull/36930

NumPy 1.26.2, SciPy 1.11.4 https://github.com/sagemath/sage/pull/36752

CVXpy 1.4.1, SCS 3.2.3, osqp_python 0.6.3, CVXOPT 1.3.2, CyLP 0.92.2, add clarabel solver https://github.com/sagemath/sage/pull/36439

NetworkX 3.2.1 https://github.com/sagemath/sage/pull/36750

igraph 0.10.8, python_igraph 0.11.3 https://github.com/sagemath/sage/pull/36750

GAP can now be taken from the system. https://github.com/sagemath/sage/pull/36792

QEPCAD B 1.74 https://github.com/sagemath/sage/issues/36835

Cython 3.0.6 https://github.com/sagemath/sage/pull/36785

For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_develop

## Availability of Sage 10.3 and installation help

The Sage 10.3 release cycle has just been started. The first development release, 10.3.beta0, was released on Dec 5, 2023. The current development release is 10.3.beta4, released on Dec 26, 2023.

### Sources

The source code is available in the [Sage GitHub repository](https://github.com/sagemath/sage/tree/develop).

### Known problems and workarounds

### Help

See [README.md](https://github.com/sagemath/sage/blob/develop/README.md) in the source distribution for installation instructions.

Visit [sage-support](https://groups.google.com/forum/#!forum/sage-support) for installation help.


## More details

* [GitHub issues/PRs with milestone 10.3](https://github.com/sagemath/sage/milestone/155)

* [Diff from 10.2](https://github.com/sagemath/sage/compare/10.2...develop#files_bucket)
