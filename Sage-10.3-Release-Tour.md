Current development cycle (2024)

See https://github.com/sagemath/sage/wiki/Sage-10.2-Release-Tour for the release tour of Sage 10.2.

## JupyterLab, Notebook 7, IPython 8.18

JupyterLab is now a standard package. The Jupyter notebook has been upgraded to version 7.0.x, which is now based on JupyterLab technology. [#36129](https://github.com/sagemath/sage/pull/36129)

IPython has been upgraded from 8.6 to 8.18.x ([changelog](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#ipython-8-17-8-17-1)). Highlights include [improved auto-suggestions](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#ipython-8-9-0). Sage developers may be interested in the API for [dynamic documentation dispatch](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#dynamic-documentation-dispatch) and [support for PEP-678 Exception Notes](https://ipython.readthedocs.io/en/stable/whatsnew/version8.html#support-for-pep-678-exception-notes) [#36129](https://github.com/sagemath/sage/pull/36129), [#36823](https://github.com/sagemath/sage/pull/36823)

## Matroids

https://github.com/sagemath/sage/pull/36842

## Geometry

Cythonize LatticePolytope.normal_form(algorithm='palp_native'), change to default, add as a Polyhedron method] https://github.com/sagemath/sage/pull/36031

## Generic groups and rings

- There is now a generic `has_order()` function for group elements. [#36806](https://github.com/sagemath/sage/pull/36806)
- The `ProductTree` class now has a `.interpolation()` method, which computes an inverse to `.remainders()`. [#36456](https://github.com/sagemath/sage/pull/36456)

## Number Theory

- Ideals of non-maximal orders in number fields are now supported. [#35762](https://github.com/sagemath/sage/pull/35762)
- Class groups of (definite) binary quadratic forms are now available. [#36184](https://github.com/sagemath/sage/pull/36184) [#37074](https://github.com/sagemath/sage/pull/37074)

## Elliptic Curves

- Elliptic-curve morphisms now have a specialized parent object. [#36972](https://github.com/sagemath/sage/pull/36972)
- Sums of elliptic-curve morphisms are now available. [#36637](https://github.com/sagemath/sage/pull/36637)
- Classical modular polynomials can now be obtained by simply calling `classical_modular_polynomial(l)`. [#36190](https://github.com/sagemath/sage/pull/36190)
- The `.division_field()` method for elliptic curves now supports composite orders. [#35936](https://github.com/sagemath/sage/pull/35936)
- Bröker's algorithm to construct supersingular elliptic curves is now available. [#36665](https://github.com/sagemath/sage/pull/36665)

## New developer tools

### Doctest failures are shown in the "Files changed" tab on PRs

The "Build & Test" workflow on GitHub Actions, which runs automatically on every PR, now shows any doctest failures and warnings next to the doctest in the "Files changed" tab. This is similar to Codecov annotations. [#36938](https://github.com/sagemath/sage/pull/36938)

Doctest failures in unmodified files appear at the end, in the section "Unchanged files with check annotations".

<img width="712" alt="Screenshot 2024-02-02 at 10 21 48 PM" src="https://github.com/sagemath/sage/assets/8345221/f4c69d8f-1d7e-4469-8982-97ce544a723d">


### Dev container configurations for all tested Linux platforms

The directory [.devcontainer/](https://github.com/sagemath/sage/tree/develop/.devcontainer) now contains dev container configurations for all Linux platforms for which we build Docker containers on GitHub Actions. This allows them to be selected in VS Code (with the Dev Containers extension) and on GitHub when creating GitHub Codespaces. [#36954](https://github.com/sagemath/sage/pull/36954)

The section on portability testing in the Sage Developer Guide now shows a [table with links to GitHub Packages](https://deploy-livedoc--sagemath.netlify.app/html/en/developer/portability_testing#using-our-pre-built-docker-images-published-on-ghcr-io) and friendly "Run in GitHub Codespaces" buttons.

[<img width="775" alt="Screenshot 2024-02-02 at 9 31 23 PM" src="https://github.com/sagemath/sage/assets/8345221/d520d722-6a7f-4245-acbe-b096eb71410c">](https://deploy-livedoc--sagemath.netlify.app/html/en/developer/portability_testing#using-our-pre-built-docker-images-published-on-ghcr-io)

Another new dev container configuration "tox-docker-in-docker" enables [portability work in GitHub Codespaces via Docker-in-Docker](https://deploy-livedoc--sagemath.netlify.app/html/en/developer/portability_testing#testing-sage-on-a-different-platform-using-docker), which may be valuable for those developers who cannot run Docker on their own computers.

### OS-dependent doctest tags

It is now possible to mark doctests with tags `# known bug: macos` and `# known bug: linux`. [#36989](https://github.com/sagemath/sage/pull/36989)

### `sage --package metrics`

This is a new tool to assist discussions of the Sage distribution. [#36977](https://github.com/sagemath/sage/pull/36977)

Another new command is `sage --package properties`. [#37018](https://github.com/sagemath/sage/pull/37018)

### `sage -fixdistributions`

https://github.com/sagemath/sage/pull/36135

### `sage_setup.autogen.flint`

The Cython `*.pxd` files for the FLINT library are now autogenerated. [#36449](https://github.com/sagemath/sage/pull/36449)

### Customizing GH Actions workflows in forked repositories

Since the 10.2 release cycle, the Sage CI on GitHub Actions applies open pull requests with "blocker" priority as patches ("CI fixes"). By default, these blocker PRs come from the main Sage repository [sagemath/sage](https://github.com/sagemath/sage). This can now be customized: When a repository variable `SAGE_CI_FIXES_FROM_REPOSITORIES` is set in a fork, it is used instead as the source(s) of the CI fixes; this gives better control in decentralized development. When set to `none`, this also makes it possible to see the "ground truth". [#36686](https://github.com/sagemath/sage/pull/36686)


## Package upgrades and configuration changes

[FLINT](https://flintlib.org/), the Fast Library for Number Theory, has been upgraded from 2.9.0 to the new major version 3 ([release notes 3.0.0](https://flintlib.org/doc/history.html#flint-3-0-0), [3.0.1](https://flintlib.org/doc/history.html#flint-3-0-1)). The new version has absorbed the functionality of the libraries Arb (the basis for `RealBallField` and `ComplexBallField` in Sage) and Antic (functionality for algebraic number fields and binary quadratic forms, so far not directly used by the Sage library), as well as Calcium (for [exact real and complex arithmetic](https://flintlib.org/doc/introduction_calcium.html), including transcendental extensions, so far not used by the Sage library). [#35848](https://github.com/sagemath/sage/pull/35848), [#36901](https://github.com/sagemath/sage/pull/36901), [#36930](https://github.com/sagemath/sage/pull/36930)

gmp 6.3.0, mpc 1.3.1, mpfr 4.2.1, mpfrcx 0.6.3, gmpy2 2.2.0a1 [#36351](https://github.com/sagemath/sage/pull/36351)

NumPy has been upgraded from 1.26.1 to 1.26.3 ([release notes 1.26.2](https://github.com/numpy/numpy/releases/tag/v1.26.2), [1.26.3](https://github.com/numpy/numpy/releases/tag/v1.26.3)) and SciPy from 1.11.3 to 1.11.4 ([release notes](https://docs.scipy.org/doc/scipy/release/1.11.4-notes.html)). [#36752](https://github.com/sagemath/sage/pull/36752), [#37000](https://github.com/sagemath/sage/pull/37000)

OpenBLAS has been upgraded from 0.3.25 to 0.3.26 ([release notes](https://github.com/OpenMathLib/OpenBLAS/releases/tag/v0.3.26)). [#37005](https://github.com/sagemath/sage/pull/37005)

CVXpy 1.4.1, SCS 3.2.3, osqp_python 0.6.3, CVXOPT 1.3.2, CyLP 0.92.2, add clarabel solver https://github.com/sagemath/sage/pull/36439

NetworkX has been upgraded from version 3.1 to 3.2.1 ([release notes 3.2](https://networkx.org/documentation/stable/release/release_3.2.html), [3.2.1](https://networkx.org/documentation/stable/release/release_3.2.1.html)). [#36750](https://github.com/sagemath/sage/pull/36750)

igraph 0.10.8, python_igraph 0.11.3. [#36750](https://github.com/sagemath/sage/pull/36750)

GAP can now be taken from the system. [#36792](https://github.com/sagemath/sage/pull/36792)

QEPCAD B 1.74 [#36835](https://github.com/sagemath/sage/issues/36835)

Cython 3.0.7 [#36785](https://github.com/sagemath/sage/pull/36785), [#36928](https://github.com/sagemath/sage/pull/36928)

polymake has been upgraded from 4.9 to 4.11, which improves Perl compatibility by adding support for version 5.38. [#36878](https://github.com/sagemath/sage/pull/36878)

ECL has been upgraded to version 23.9.9. [#37044](https://github.com/sagemath/sage/pull/37044)

For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_develop

## Availability of Sage 10.3 and installation help

The Sage 10.3 release cycle began in Dec 2023. The first development release, 10.3.beta0, was released on Dec 5, 2023. The current development release is 10.3.beta7, released on Feb 2, 2024.

### Sources

The source code is available in the [Sage GitHub repository](https://github.com/sagemath/sage/tree/develop).

### Known problems and workarounds

### Help

See [README.md](https://github.com/sagemath/sage/blob/develop/README.md) in the source distribution for installation instructions.

Visit [sage-support](https://groups.google.com/forum/#!forum/sage-support) for installation help.


## More details

* [GitHub issues/PRs with milestone 10.3](https://github.com/sagemath/sage/milestone/155)

* [Diff from 10.2](https://github.com/sagemath/sage/compare/10.2...develop#files_bucket)
