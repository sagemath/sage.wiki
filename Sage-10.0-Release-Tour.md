[Sage 10.0](https://github.com/sagemath/sage/releases/tag/10.0) was released on May 20, 2023.

Here is an overview of some of the main changes in this version.

## Documentation

The built [HTML documentation of the current development version](https://sagemath-tobias.netlify.app/) is now available with a stable URL.

Here are shortcuts to: [Reference Manual](https://sagemath-tobias.netlify.app/reference/index.html) &nbsp;&bull;&nbsp; [Developer Guide](https://sagemath-tobias.netlify.app/developer/index.html) &nbsp;&bull;&nbsp; [Installation Guide](https://sagemath-tobias.netlify.app/installation/index.html), which are embedded permanently in the [wiki home](https://github.com/sagemath/sage/wiki#documentation).

The developer guide has been updated with the new workflow on GitHub.

Code blocks in the HTML documentation now have a copy button in the top right corner, thanks to [executablebooks/sphinx-copybutton](https://github.com/executablebooks/sphinx-copybutton). It is configured so that it strips away prompts, comments, and output from doctests, making it more convenient to try out an example. [#35304](https://github.com/sagemath/sage/pull/35304)

## Graphics

### Camera positioning for 3D graphics

Now the camera is positioned such that the line from the camera to the center of the bounding sphere of the 3D graphics objects makes an angle of 60 degrees with x-axis and an angle of 30 degrees with z-axis and the field of view of the camera looking at the center has an angle of 45 degrees. Thus 3D graphics does not get out of the bounding box while you rotate it, anymore! [#34822](https://github.com/sagemath/sage/issues/34822) 

For an example, try to rotate this
```py
sage: var('x,y,z')
sage: implicit_plot3d((sqrt(x*x+y*y)-3)^2 + z*z - 1, (x,-4,4), (y,-4,4), (z,-1,1))
```

There is an interactive version of the release tour at https://cocalc.com/wstein/support/sage-10.0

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

## Combinatorics

### A bijectionist's toolkit

This toolbox allows to list all possible bijections $S: A\to B$ between two finite sets $A$ and $B$ of the same cardinality under various constraints, or all possible 'statistics', i.e., functions $s: A\to Z$ to some other set $Z$ which are equidistributed with a given statistic $\tau: B\to Z$.  For example, suppose we are looking for a bijection between Dyck paths and binary trees that sends concatenation of paths to attaching the second binary tree as a right child of the rightmost node of the first binary tree.  Then we could proceed as follows:
```py
sage: N = 4
sage: A = [dyck_word for n in range(1, N) for dyck_word in DyckWords(n)]
sage: B = [binary_tree for n in range(1, N) for binary_tree in BinaryTrees(n)]
sage: concat_path = lambda D1, D2: DyckWord(list(D1) + list(D2))
sage: concat_tree = lambda B1, B2: concat_path(B1.to_dyck_word(),
....:                                          B2.to_dyck_word()).to_binary_tree()
sage: bij = Bijectionist(A, B)
sage: bij.set_intertwining_relations((2, concat_path, concat_tree))
sage: for D in sorted(bij.minimal_subdistributions_iterator(), key=lambda x: (len(x[0][0]), x)):
....:     ascii_art(D)
( [ /\ ], [ o ] )
(           [ o   ] )
(           [  \  ] )
( [ /\/\ ], [   o ] )
(           [   o ] )
( [  /\  ]  [  /  ] )
( [ /  \ ], [ o   ] )
(             [ o     ] )
(             [  \    ] )
(             [   o   ] )
(             [    \  ] )
( [ /\/\/\ ], [     o ] )
(             [ o   ] )
(             [  \  ] )
(             [   o ] )
( [    /\  ]  [  /  ] )
( [ /\/  \ ], [ o   ] )
(             [   o   ] )
( [  /\    ]  [  / \  ] )
( [ /  \/\ ], [ o   o ] )
(                     [   o,     o ] )
(                     [  /      /  ] )
( [           /\   ]  [ o      o   ] )
( [  /\/\    /  \  ]  [  \    /    ] )
( [ /    \, /    \ ], [   o  o     ] )   
```
This package is particularly useful as a partner of FindStat:
```py
sage: findmap(list(bij.minimal_subdistributions_iterator()))
0: Mp00034 (quality [100])
1: Mp00061oMp00023 (quality [100])
2: Mp00018oMp00140 (quality [100])
```

### Plane partition symmetry classes

There are a number of symmetries that can be imposed on plane partitions. Sage can now handle various combinations of the most common symmetries. [#35037](https://github.com/sagemath/sage/pull/35037)
```py
sage: [PlanePartitions([2*n,2*n,2*n], symmetry='TSSCPP').cardinality() for n in range(1,8)]
[1, 2, 7, 42, 429, 7436, 218348]
sage: [AlternatingSignMatrices(n).cardinality() for n in range(1,8)]
[1, 2, 7, 42, 429, 7436, 218348]
```

### Specht modules for diagrams

One construction of irreducble representations for the symmetric group $S_n$ is given by Specht, where for a partition $\lambda$, the irreducible representation $V(\lambda)$ is given in terms of row symmetrizers and column asymmetrizers. This was then generalized for arbitrary diagrams. This provides an implementation of these modules, as well as being able to compute, e.g., their Frobenius character. [#35036](https://github.com/sagemath/sage/pull/35036)
```py
sage: S = Partition([3,2,1]).specht_module(QQ)
sage: S.frobenius_image()
1/45*p[1, 1, 1, 1, 1, 1] - 1/9*p[3, 1, 1, 1] - 1/9*p[3, 3] + 1/5*p[5, 1]
sage: s = SymmetricFunctions(QQ).s()
sage: s(S.frobenius_image())
s[3, 2, 1]

sage: from sage.combinat.diagram import Diagram
sage: D = Diagram([(0,0), (1,1), (2,2), (2,3)])
sage: SM = D.specht_module(QQ)
sage: s = SymmetricFunctions(QQ).s()
sage: s(SM.frobenius_image())
s[2, 1, 1] + s[2, 2] + 2*s[3, 1] + s[4]
```

### Bug fixes

- Skew tableaux are now hashable. [#35138](https://github.com/sagemath/sage/pull/35138)
- Key polynomials now are a properly implemented graded ring. [#35115](https://github.com/sagemath/sage/pull/35115)

## Linear Algebra

- Kernels of matrices modulo composite integers can now be computed using [`.left_kernel_matrix()`](https://doc.sagemath.org/html/en/reference/matrices/sage/matrix/matrix2.html#sage.matrix.matrix2.Matrix.left_kernel_matrix) and [`.right_kernel_matrix()`](https://doc.sagemath.org/html/en/reference/matrices/sage/matrix/matrix2.html#sage.matrix.matrix2.Matrix.right_kernel_matrix). [#34862](https://github.com/sagemath/sage/issues/34862)

## Algebra

### New algebras

- $q$-commuting Laurent polynomials are defined analogously to the $q$-commuting polynomials and play an important role is quantum cluster algebras. [#35054](https://github.com/sagemath/sage/pull/35054)
- The integer valued polynomials are the set of polynomials $p$ such that $p(n) \in \mathbb{Z}$ for all $n \in \mathbb{Z}$. [#34988](https://github.com/sagemath/sage/pull/34988)

### Improvements

- Lazy series will update their approximate order as appropriate when getting coefficients. [#35265](https://github.com/sagemath/sage/pull/35265)
- The Weyl character ring (and corresponding fusion ring) know they are commutative with faster multiplication for `style='coroots'`. [#35186](https://github.com/sagemath/sage/pull/35186)

## Elliptic Curves

- Elliptic curves over finite fields now have a [`.twists()`](https://doc.sagemath.org/html/en/reference/arithmetic_curves/sage/schemes/elliptic_curves/ell_finite_field.html#sage.schemes.elliptic_curves.ell_finite_field.EllipticCurve_finite_field.twists) method to enumerate all twists. [#34782](https://github.com/sagemath/sage/issues/34782)
- Elliptic curves over finite fields now have a [`.torsion_basis()`](https://doc.sagemath.org/html/en/reference/arithmetic_curves/sage/schemes/elliptic_curves/ell_finite_field.html#sage.schemes.elliptic_curves.ell_finite_field.EllipticCurve_finite_field.torsion_basis) method to compute bases of $n$‑torsion subgroups. [#34718](https://github.com/sagemath/sage/issues/34718)
- Isogenies now support a [`.matrix_on_subgroup()`](https://doc.sagemath.org/html/en/reference/arithmetic_curves/sage/schemes/elliptic_curves/hom.html#sage.schemes.elliptic_curves.hom.EllipticCurveHom.matrix_on_subgroup) method. [#35164](https://github.com/sagemath/sage/pull/35164)

## Group Theory

- `AdditiveAbelianGroupWrapper` now has a static [`from_generators()`](https://doc.sagemath.org/html/en/reference/groups/sage/groups/additive_abelian/additive_abelian_wrapper.html#sage.groups.additive_abelian.additive_abelian_wrapper.AdditiveAbelianGroupWrapper.from_generators) method to construct a group from *not necessarily independent* elements. [#35270](https://github.com/sagemath/sage/pull/35270)

## Drinfeld Modules

- Drinfeld $\mathbb{F}_q[T]$-modules are now implemented, see the [documentation](https://doc.sagemath.org/html/en/reference/drinfeld_modules/index.html) for all the new features. [#35026](https://github.com/sagemath/sage/pull/35026)

## Package upgrades

GAP has been upgraded to 4.12.2. [#35093](https://github.com/sagemath/sage/pull/35093)

SciPy has been upgraded from 1.9.x to 1.10.1 ([Release notes 1.10](https://docs.scipy.org/doc/scipy/release.1.10.0.html)). [#35082](https://github.com/sagemath/sage/pull/35082)

polymake has been upgraded to 4.9 ([Release notes 4.8](https://polymake.org/doku.php/news/release_4_8), [4.9](https://polymake.org/doku.php/news/release_4_9)). [#35085](https://github.com/sagemath/sage/pull/35085)

msolve has been upgraded to 0.4.9. [#35159](https://github.com/sagemath/sage/pull/35159)

Normaliz has been upgraded to 3.10.0. [#35140](https://github.com/sagemath/sage/pull/35140)

For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_stable


## New developer tools, modularization, deprecations

The new command `sage --tox -e cython-lint -- FILES...` checks Cython source files for common mistakes and style violations. [#35385](https://github.com/sagemath/sage/pull/35385)

A linter rule (`sage --tox -e relint -- FILES...`) now enforces that Sage library code [should not use imports from `sage.PAC.KAGE.all` modules](https://sagemath-tobias.netlify.app/developer/packaging_sage_library.html#module-level-runtime-dependencies) when `sage.PAC.KAGE` is an [implicit namespace package](https://sagemath-tobias.netlify.app/developer/packaging_sage_library.html#ordinary-packages-vs-implicit-namespace-packages).

A new tool for developers is available that assists with updating imports in the source code: `sage --fiximports` edits Python sources in a single file, directory, or in the whole source tree, replacing `sage.PAC.KAGE.all` imports by imports from the specific source module. [#34945](https://github.com/sagemath/sage/issues/34945)

Many more packages have been changed from ordinary packages to implicit namespace packages, and the corresponding imports from `.all` modules have been replaced accordingly. 
[#35110](https://github.com/sagemath/sage/pull/35110)
[#35012](https://github.com/sagemath/sage/pull/35012)
[#35033](https://github.com/sagemath/sage/pull/35033)
[#35090](https://github.com/sagemath/sage/pull/35090)
[#35098](https://github.com/sagemath/sage/pull/35098)
[#35099](https://github.com/sagemath/sage/pull/35099)
[#35105](https://github.com/sagemath/sage/pull/35105)
[#35106](https://github.com/sagemath/sage/pull/35106)
[#35107](https://github.com/sagemath/sage/pull/35107)
[#35119](https://github.com/sagemath/sage/pull/35119)
[#35322](https://github.com/sagemath/sage/pull/35322)
[#35366](https://github.com/sagemath/sage/pull/35366)
[#35372](https://github.com/sagemath/sage/pull/35372)

The functions `is_Algebra`, `is_CommutativeAlgebra`, `is_FiniteField`, as well as `is_Polynomial`, `is_MPolynomial`, `is_NumberFieldElement` have been deprecated; new abstract base classes are available for equivalent `isinstance` tests. [#35076](https://github.com/sagemath/sage/pull/35076) [#35100](https://github.com/sagemath/sage/pull/35100) [#35253](https://github.com/sagemath/sage/pull/35253) [#35240](https://github.com/sagemath/sage/pull/35240)

Several new [`Feature`s](https://sagemath-tobias.netlify.app/reference/misc/sage/features.html) have been defined: Some indicate the presence of some standard packages in the Sage distribution, which may be missing in modularized deployments. Others [indicate the presence of portions of the Sage library](https://sagemath-tobias.netlify.app/reference/misc/sage/features/sagemath.html).  They can be used for [conditionalizing doctests via `# optional` directives](https://sagemath-tobias.netlify.app/developer/packaging_sage_library.html#preparing-doctests). [#35136](https://github.com/sagemath/sage/pull/35136) [#35237](https://github.com/sagemath/sage/pull/35237) [#35266](https://github.com/sagemath/sage/pull/35266) [#35267](https://github.com/sagemath/sage/pull/35267) [#35314](https://github.com/sagemath/sage/pull/35314)

Sage 10.0 continues to support Python versions 3.8–3.11. Developers who need newer features for typing annotations can now [use the backport package ``typing_extensions``](https://sagemath-tobias.netlify.app/developer/coding_in_python.html#python-language-standard) in the Sage library. [#35203](https://github.com/sagemath/sage/pull/35203)

## Availability of Sage 10.0 and installation help

### Sources

The Sage 10.0 source code is available in the [Sage GitHub repository](https://github.com/sagemath/sage/tree/develop).

Sage builds successfully on the following platforms:
* **Linux 64-bit** (x86_64)
  * ubuntu-{[trusty](https://launchpad.net/ubuntu/trusty)-toolchain-gcc_9,[xenial](https://launchpad.net/ubuntu/xenial)-toolchain-gcc_9, [bionic](https://launchpad.net/ubuntu/bionic)-gcc_8-python3.8, [focal](https://launchpad.net/ubuntu/focal), [jammy](https://launchpad.net/ubuntu/jammy), [kinetic](https://launchpad.net/ubuntu/kinetic), [lunar](https://launchpad.net/ubuntu/lunar)} 
  * debian-{[buster](https://wiki.debian.org/DebianBuster), [bullseye](https://wiki.debian.org/DebianBullseye), [bookworm](https://wiki.debian.org/DebianBookworm), [sid](https://wiki.debian.org/DebianUnstable)}
  * linuxmint-{[19](https://linuxmint.com/rel_tara_cinnamon.php), [19.3](https://linuxmint.com/rel_tricia_cinnamon.php), [20.1](https://www.linuxmint.com/rel_ulyssa_cinnamon_whatsnew.php), [20.2](https://linuxmint.com/rel_uma_cinnamon.php), [21](https://linuxmint.com/rel_vanessa_cinnamon.php), [21.1](https://www.linuxmint.com/rel_vera_cinnamon_whatsnew.php)}
  * fedora-{[29](https://docs.fedoraproject.org/en-US/fedora/f29/release-notes/), [30](https://docs.fedoraproject.org/en-US/fedora/f30/release-notes/), [31](https://docs.fedoraproject.org/en-US/fedora/f31/release-notes/), [32](https://docs.fedoraproject.org/en-US/fedora/f32/release-notes/), [33](https://docs.fedoraproject.org/en-US/fedora/f33/release-notes/), [34](https://docs.fedoraproject.org/en-US/fedora/f34/release-notes/), [35](https://docs.fedoraproject.org/en-US/fedora/f35/release-notes/), [36](https://docs.fedoraproject.org/en-US/fedora/f36/release-notes/), [37](https://docs.fedoraproject.org/en-US/fedora/f37/release-notes/), [38](https://fedoraproject.org/wiki/Releases/38/ChangeSet)}
  * centos-{7-devtoolset-gcc_11, [stream-8](https://www.centos.org/centos-stream/)-python3.9, [stream-9](https://www.centos.org/centos-stream/)-python3.9}
  * archlinux
  * gentoo
  * opensuse-{[15.3](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.3/), [15.4](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.4/), [tumbleweed](https://get.opensuse.org/tumbleweed/)}
  * conda-forge
* **Linux 32-bit** (i386/i686)
  * ubuntu-bionic-gcc_8
  * debian-buster
* **macOS (Intel)** (x86_64) - with [Homebrew](https://brew.sh/) or without
  * macOS 11.x (Big Sur)
  * macOS 12.x (Monterey)
  * macOS 13.x (Ventura)
* **macOS (Apple Silicon, M1/M2)**  - with [Homebrew](https://brew.sh/) or without
  * Make sure that `/usr/local` does not contain an old copy of homebrew (or other software) for x86_64 that you may have copied from an old machine. Homebrew for the M1/M2 is installed in `/opt/homebrew`, not `/usr/local`.
  * Be sure to follow the [README](https://github.com/sagemath/sage/blob/develop/README.md) and the instructions that the `./configure` command issues regarding the installation of system packages from Homebrew or conda.

You can also [build Sage on top of conda-forge](https://doc.sagemath.org/html/en/installation/conda.html) on Linux and macOS.

**Sage 10.0 does not support Cygwin; use Windows Subsystem for Linux instead.** 
Because of unresolved problems with standard packages GIAC ([#34269](https://github.com/sagemath/sage/issues/34269)), ECL ([#34127](https://github.com/sagemath/sage/issues/34127)), Maxima ([#30796](https://github.com/sagemath/sage/issues/30796)), and the rebasing facility ([#34223](https://github.com/sagemath/sage/issues/34223)), Sage 10.0 does not support Cygwin. Users on Windows 10 and 11 can migrate to using [WSL as described in our installation guide](https://doc.sagemath.org/html/en/installation//index.html#windows). A convenient way to use such an installation of Sage is via VS Code's WSL remote. [#34301](https://github.com/sagemath/sage/issues/34301), [#30484](https://github.com/sagemath/sage/issues/30484)

### Known problems and workarounds

- On fedora-38-minimal, archlinux-minimal, opensuse-tumbleweed-minimal, building openblas fails (when not provided by the system). Fixed by [#35371](https://github.com/sagemath/sage/pull/35371).
- On GCC 13 platforms (e.g., fedora-38), the optional package 4ti2 fails to build. Fixed by [#35570](https://github.com/sagemath/sage/pull/35570).

### Binaries

* The easiest way to install Sage 10.0 on Linux is through a distribution that provides it, see [repology.org: sagemath](https://repology.org/project/sagemath/versions). As of 2023-05-24, packages for Arch Linux, Gentoo, and nixpkgs (unstable) are already available.

### Help

See [README.md](https://github.com/sagemath/sage/blob/develop/README.md) in the source distribution for installation instructions.

Visit [sage-support](https://groups.google.com/forum/#!forum/sage-support) for installation help.


## More details

* [GitHub issues/PRs with milestone 10.0](https://github.com/sagemath/sage/milestone/152?closed=1)

* [Diff from 9.8](https://github.com/sagemath/sage/compare/9.8...10.0#files_bucket)
