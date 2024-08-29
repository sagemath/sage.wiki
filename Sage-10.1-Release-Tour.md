[Sage 10.1](https://github.com/sagemath/sage/releases/tag/10.1) was released on Aug 20, 2023.

Here is an overview of some of the main changes in this version.

## Graph Theory

After a period of deprecation ([#22349](https://github.com/sagemath/sage/issues/22349) and [#27408](https://github.com/sagemath/sage/issues/27408)), graph vertices and edges are no longer sorted by default. [#36073](https://github.com/sagemath/sage/pull/36073)

```py
sage: G = Graph([(20, 21, 1), (4, 5, 2)])
sage: G.vertices()
[20, 21, 4, 5]
sage: G.vertices(sort=True)
[4, 5, 20, 21]
sage: G.vertices(sort=True, key=lambda x: -x)
[21, 20, 5, 4]
sage: G.edges()
[(20, 21, 1), (4, 5, 2)]
sage: G.edges(sort=True)
[(4, 5, 2), (20, 21, 1)]
sage: G.edges(sort=True, key=lambda e: e[2])
[(20, 21, 1), (4, 5, 2)]
```


## Algebra

Sage now provides implementations of the following algebras:

- Octonions [#35630](https://github.com/sagemath/sage/pull/35630)
- The 27 dimensional exceptional Jordan algebra [#35629](https://github.com/sagemath/sage/pull/35629)
- Twisted affine Lie algebras [#35591](https://github.com/sagemath/sage/pull/35591)
- Casimir elements of the universal enveloping algebras of finite dimensional Lie algebras [#35590](https://github.com/sagemath/sage/pull/35590)
- Down-up algebras and their Verma modules [#35484](https://github.com/sagemath/sage/pull/35484)

There were some bug fixes for Specht modules of the symmetric group. [#35432](https://github.com/sagemath/sage/pull/35432).

## Elliptic curves

- `.lift_x()` is now deterministic. [#35644](https://github.com/sagemath/sage/pull/35644)
- Composite isogenies of prime-power degree are now computed using faster "sparse strategies". [#34965](https://github.com/sagemath/sage/pull/34965)
- Comparison of elliptic-curve morphisms is now much faster in some specific cases. [#35494](https://github.com/sagemath/sage/pull/35494)
- `.set_order()` on elliptic-curve points now supports an optional `multiple=` keyword argument. [#35935](https://github.com/sagemath/sage/pull/35935)

## Hyperplane arrangements

A type B version of the Ish arrangement was added as an example based on a recent preprint of Tran and Tsujie. [#35757](https://github.com/sagemath/sage/pull/35757)

## Recognisable Series and k-Regular Sequences

Recognisable Series and [k-regular sequences](https://en.wikipedia.org/wiki/K-regular_sequence) have been implemented in the last releases; as of 10.1, the support is no longer considered to be experimental. [#21202](https://github.com/sagemath/sage/issues/21202)

## Drinfeld Modules

- Several improvements in the computation of morphisms between two Drinfeld modules. See [#35527](https://github.com/sagemath/sage/pull/35527) for more details
- The logarithm and the exponential of Drinfeld modules over fields of generic characteristics are now implemented [#35260](https://github.com/sagemath/sage/pull/35260)
- It is now possible to compute the set of basic $J$-invariants [#35057](https://github.com/sagemath/sage/pull/35057)

## Symplectic manifolds

New operations regarding [symplectic forms](https://doc.sagemath.org/html/en/reference/manifolds/sage/manifolds/differentiable/symplectic_form.html) have been added [#35354](https://github.com/sagemath/sage/pull/35354)

## Knot theory

We have changed the convention of how `PD` codes should be read from *clockwise* to *counterclockwise* as this is the most commonly used method (see [#35665](https://github.com/sagemath/sage/pull/35665)).

## Package upgrades

mpmath has been upgraded to 1.3.0. [#35929](https://github.com/sagemath/sage/pull/35929)

[NetworkX](https://networkx.org) has been upgraded from 2.8.x to 3.1 ([release notes 3.0](https://networkx.org/documentation/stable/release/release_3.0.html), [3.1](https://networkx.org/documentation/stable/release/release_3.1.html)). [#35671](https://github.com/sagemath/sage/pull/35671)

The optional package [igraph](https://igraph.org) and its Python bindings have been upgraded to 0.10.4 ([release notes 0.10.3](https://igraph.org/2022/12/30/igraph-0.10.3-c.html), [0.10.4](https://igraph.org/2023/01/27/igraph-0.10.4-c.html)). [#35671](https://github.com/sagemath/sage/pull/35671)

The optional package [SymEngine](https://github.com/symengine/symengine) and its Python bindings have been upgraded to 0.10.x. [#35713](https://github.com/sagemath/sage/pull/35713)

The optional package barvinok has been upgraded to 0.41.7. [#35839](https://github.com/sagemath/sage/pull/35839)

[OpenBLAS](https://github.com/xianyi/OpenBLAS) has been upgraded to 0.3.23. [#35371](https://github.com/sagemath/sage/pull/35371)


For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_stable

## New developer tools, modularization, deprecations

### Block-scoped `# optional` doctest tags

[Doctests can now be conditionalized](https://sagemath-tobias.netlify.app/developer/coding_basics.html#special-markup-to-influence-doctests) on the presence of optional packages or other features using block-scoped doctest tags. This fills the gap between doctest tags on individual doctest lines and file-scoped doctest tags. [#35749](https://github.com/sagemath/sage/pull/35749) 

Examples in [`src/sage/numerical/backends/cvxpy_backend.pyx`](https://github.com/sagemath/sage/blob/develop/src/sage/numerical/backends/cvxpy_backend.pyx#L1):

- A file-scoped doctest tag
  ```py
  # sage.doctest: optional - cvxpy
  r"""
  CVXPY Backend
  ...
  ```
- Tags in individual doctest lines
  ```py
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/GLPK"); p.solve()            # optional - cvxopt
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/GLPK_MI"); p.solve()         # optional - cvxopt
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/CVXOPT"); p.solve()          # optional - cvxopt
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/GLOP"); p.solve()            # optional - ortools
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/PDLP"); p.solve()            # optional - ortools
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/CBC"); p.solve()             # optional - cylp
  0.0     
  ``` 
- Using block-scoped tags, the above could be written
  ```py
  sage: # optional - cvxopt
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/GLPK"); p.solve()            
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/GLPK_MI"); p.solve()         
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/CVXOPT"); p.solve()          
  0.0
  sage: # optional - ortools
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/GLOP"); p.solve()            
  0.0
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/PDLP"); p.solve()            
  0.0
  sage: # optional - cylp
  sage: p = MixedIntegerLinearProgram(solver="CVXPY/CBC"); p.solve()            
  0.0     
  ``` 

### `# needs` doctest tags for modularized doctesting

Doctest tags for standard packages and features, enabling the [separate testing of the distribution packages of the modularized Sage library](https://sagemath-tobias.netlify.app/developer/doctesting.html#section-doctesting-venv), are now marked `# needs` instead of `# optional`. [#35749](https://github.com/sagemath/sage/pull/35749) 

Examples in [`src/sage/combinat/cluster_algebra_quiver/cluster_seed.py`](https://github.com/sagemath/sage/blob/develop/src/sage/combinat/cluster_algebra_quiver/cluster_seed.py#L1):

- A file-scoped doctest tag
  ```py
  # sage.doctest: needs sage.graphs sage.modules
  r"""
  ClusterSeed               
  ...
  ```
- Tags in individual doctest lines
  ```py
  sage: S = ClusterSeed(['A',5])
  sage: S.plot()                                                              # needs sage.plot sage.symbolic
  Graphics object consisting of 15 graphics primitives
  sage: S.plot(circular=True)                                                 # needs sage.plot sage.symbolic
  Graphics object consisting of 15 graphics primitives
  sage: S.plot(circular=True, mark=1)                                         # needs sage.plot sage.symbolic
  Graphics object consisting of 15 graphics primitives    
  ``` 
- Using block-scoped tags, the above could be written
  ```py
  sage: # needs sage.plot sage.symbolic
  sage: S = ClusterSeed(['A',5])
  sage: S.plot()                                                             
  Graphics object consisting of 15 graphics primitives
  sage: S.plot(circular=True)                                                 
  Graphics object consisting of 15 graphics primitives
  sage: S.plot(circular=True, mark=1)                                        
  Graphics object consisting of 15 graphics primitives     
  ``` 

### `sage -fixdoctests`

Sage provides a development tool that assists with updating doctests, [`sage -fixdoctests`](https://sagemath-tobias.netlify.app/developer/doctesting.html#the-doctest-fixer). It has now been documented and expanded to assist with modularization tasks. [#35749](https://github.com/sagemath/sage/pull/35749), [#36024](https://github.com/sagemath/sage/pull/36024), [#36034](https://github.com/sagemath/sage/pull/36034)

When a file uses a file-level ``# sage.doctest: optional/needs FEATURE`` directive, the
doctest fixer automatically removes the redundant ``# optional/needs FEATURE``
tags from all ``sage:`` lines. Likewise, when a block-scoped doctest tag
``sage: # optional/needs FEATURE`` is used, then the doctest fixer removes
redundant tags from all doctests in this scope. For example:

```py
# sage.doctest: optional - sirocco sage.rings.number_field
r"""
...

EXAMPLES::

    sage: # needs sage.modules sage.rings.number_field
    sage: Q5 = QuadraticField(5)
    sage: V = Q5^42                                 # optional - sage.modules
    sage: T = transmogrify(V)           # optional - bliss sirocco
```

is automatically transformed to:

```py
# sage.doctest: optional - sirocco, needs sage.rings.number_field
r"""
...

EXAMPLES::

    sage: # needs sage.modules
    sage: Q5 = QuadraticField(5)
    sage: V = Q5^42
    sage: T = transmogrify(V)               # optional - bliss
```

The doctest fixer also aligns the ``# optional/needs FEATURE`` tags on
individual doctests at a fixed set of tab stops.

The doctester may issue style warnings when ``# optional/needs`` tags are
repeated on a whole block of doctests, suggesting to use a block-scoped tag
instead. The doctest fixer makes these changes automatically.

### New doctest option `--hide`

We have a new option for `sage -t` to detect doctests that need to be marked as `# optional` but are missing the tag (see [#35668](https://github.com/sagemath/sage/pull/35668) and [#34185](https://github.com/sagemath/sage/issues/34185)). If an optional package is installed, the new option pretends that it is not available during the test run.

### New distribution packages sagemath-{bliss,coxeter3,mcqd,meataxe,sirocco,tdlib}

These distribution packages ship Cython modules with compile-time dependencies on optional packages. [#35661](https://github.com/sagemath/sage/pull/35661), [#36003](https://github.com/sagemath/sage/pull/36003), [#36015](https://github.com/sagemath/sage/pull/36015)
- https://pypi.org/project/sagemath-tdlib/
- https://pypi.org/project/sagemath-meataxe/
- https://pypi.org/project/sagemath-coxeter3/
- https://pypi.org/project/sagemath-bliss/
- https://pypi.org/project/sagemath-mcqd/
- https://pypi.org/project/sagemath-sirocco/

Downstream packagers are encouraged to create corresponding packages for their distributions.
The downstream package information should as usual be placed in the `distros/` directories.


### Bootstrapping individual SPKGs

The `bootstrap` script now accepts names of SPKGs to bootstrap; this can save time compared to running the full bootstrapping process. [#35950](https://github.com/sagemath/sage/pull/35950)

### Deprecations

The functions `is_SymbolicVariable`, `is_SymbolicEquation` have been deprecated. [#35505](https://github.com/sagemath/sage/pull/35505)

## Availability of Sage 10.1 and installation help

### Sources

The Sage 10.1 source code is available in the [Sage GitHub repository](https://github.com/sagemath/sage/tree/develop).

Sage builds successfully on the following platforms:
* **Linux 64-bit** (x86_64), see [CI Linux](https://github.com/sagemath/sage/actions/workflows/ci-linux.yml)
  * ubuntu-{[trusty](https://launchpad.net/ubuntu/trusty)-toolchain-gcc_9, [xenial](https://launchpad.net/ubuntu/xenial)-toolchain-gcc_9, [bionic](https://launchpad.net/ubuntu/bionic)-gcc_8-python3.8, [focal](https://launchpad.net/ubuntu/focal), [jammy](https://launchpad.net/ubuntu/jammy), [kinetic](https://launchpad.net/ubuntu/kinetic), [lunar](https://launchpad.net/ubuntu/lunar), [mantic](https://launchpad.net/ubuntu/mantic)} 
  * debian-{[buster](https://wiki.debian.org/DebianBuster), [bullseye](https://wiki.debian.org/DebianBullseye), [bookworm](https://wiki.debian.org/DebianBookworm), [sid](https://wiki.debian.org/DebianUnstable)}
  * linuxmint-{[19](https://linuxmint.com/rel_tara_cinnamon.php), [19.3](https://linuxmint.com/rel_tricia_cinnamon.php), [20.1](https://www.linuxmint.com/rel_ulyssa_cinnamon_whatsnew.php), [20.2](https://linuxmint.com/rel_uma_cinnamon.php), [21](https://linuxmint.com/rel_vanessa_cinnamon.php), [21.1](https://www.linuxmint.com/rel_vera_cinnamon_whatsnew.php), 21.2}
  * fedora-{[29](https://docs.fedoraproject.org/en-US/fedora/f29/release-notes/), [30](https://docs.fedoraproject.org/en-US/fedora/f30/release-notes/), [31](https://docs.fedoraproject.org/en-US/fedora/f31/release-notes/), [32](https://docs.fedoraproject.org/en-US/fedora/f32/release-notes/), [33](https://docs.fedoraproject.org/en-US/fedora/f33/release-notes/), [34](https://docs.fedoraproject.org/en-US/fedora/f34/release-notes/), [35](https://docs.fedoraproject.org/en-US/fedora/f35/release-notes/), [36](https://docs.fedoraproject.org/en-US/fedora/f36/release-notes/), [37](https://docs.fedoraproject.org/en-US/fedora/f37/release-notes/), [38](https://docs.fedoraproject.org/en-US/fedora/f38/release-notes/), [39](https://fedoraproject.org/wiki/Releases/39/ChangeSet)}
  * centos-{7-devtoolset-gcc_11, [stream-8](https://www.centos.org/centos-stream/)-python3.9, [stream-9](https://www.centos.org/centos-stream/)-python3.9}
  * archlinux
  * gentoo
  * opensuse-{[15.3](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.3/), [15.4](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.4/), [15.5](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.5/), [tumbleweed](https://get.opensuse.org/tumbleweed/)}
  * conda-forge
* **Linux 32-bit** (i386/i686)
  * ubuntu-bionic-gcc_8
  * debian-buster
  * debian-bullseye
* **macOS (Intel)** (x86_64) - with [Homebrew](https://brew.sh/) or without
  * macOS 11.x (Big Sur)
  * macOS 12.x (Monterey)
  * macOS 13.x (Ventura)
* **macOS (Apple Silicon, M1/M2)**  - with [Homebrew](https://brew.sh/) or without
  * Make sure that `/usr/local` does not contain an old copy of homebrew (or other software) for x86_64 that you may have copied from an old machine. Homebrew for the M1/M2 is installed in `/opt/homebrew`, not `/usr/local`.
  * Be sure to follow the [README](https://github.com/sagemath/sage/blob/develop/README.md) and the instructions that the `./configure` command issues regarding the installation of system packages from Homebrew or conda.

You can also [build Sage on top of conda-forge](https://doc.sagemath.org/html/en/installation/conda.html) on Linux and macOS.

**Sage 10.x does not support Cygwin; use Windows Subsystem for Linux instead.** 
Because of unresolved problems with standard packages GIAC ([#34269](https://github.com/sagemath/sage/issues/34269)), ECL ([#34127](https://github.com/sagemath/sage/issues/34127)), Maxima ([#30796](https://github.com/sagemath/sage/issues/30796)), and the rebasing facility ([#34223](https://github.com/sagemath/sage/issues/34223)), Sage 10.x does not support Cygwin. Users on Windows 10 and 11 can migrate to using [WSL as described in our installation guide](https://doc.sagemath.org/html/en/installation//index.html#windows). A convenient way to use such an installation of Sage is via VS Code's WSL remote. [#34301](https://github.com/sagemath/sage/issues/34301), [#30484](https://github.com/sagemath/sage/issues/30484)

### Known problems and workarounds

The Singular package shipped by Homebrew is not suitable for Sage and can lead to crashes. Workaround: Configure Sage to build its own Singular package (`./configure --without-system-singular`). [#35934](https://github.com/sagemath/sage/pull/35934)

The latest version of ECL (23.9.9) is not suitable for Sage. Workaround: Configure Sage to build its own ECL package (`./configure --without-system-ecl`). [#36235](https://github.com/sagemath/sage/pull/36235)

On macOS, the SciPy package may fail to build when the Xcode command-line tools version 15.0 are used together with gfortran from Homebrew's GCC package. Workaround: Configure Sage to build its own gfortran (`./configure --without-system-gfortran`). [#36342](https://github.com/sagemath/sage/issues/36342)

On macOS, when the Xcode command-line tools version 15.0 are used, also ECM may fail to build. Workaround: Downgrade the Xcode command-line tools to an earlier version. [#36345](https://github.com/sagemath/sage/pull/36345)

### Help

See [README.md](https://github.com/sagemath/sage/blob/develop/README.md) in the source distribution for installation instructions.

Visit [sage-support](https://groups.google.com/forum/#!forum/sage-support) for installation help.


## More details

* [GitHub issues/PRs with milestone 10.1](https://github.com/sagemath/sage/milestone/153?closed=1)

* [Diff from 10.0](https://github.com/sagemath/sage/compare/10.0...develop#files_bucket)
