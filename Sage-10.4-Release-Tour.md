
These are the work-in-progress release notes for the upcoming 10.4 release (2024). 
For the current stable version, see the [Sage 10.3 Release Tour](https://github.com/sagemath/sage/wiki/Sage-10.3-Release-Tour) (March 2024).

## Linear algebra

Jordan decomposition of a matrix and is_semisimple() test [#37710](https://github.com/sagemath/sage/pull/37710)

Tensor products of combinatorial free modules now have a functorial construction. [#37451](https://github.com/sagemath/sage/pull/37451)

## Documentation

### Links to source code

The Reference Manual in HTML format now provides links for each class, function, and method back to the source code on GitHub. This makes it convenient to make small edits to the docstring directly on GitHub, or just to inspect the source code. [#37589](https://github.com/sagemath/sage/pull/37589)

<img width="634" alt="Screenshot 2024-04-25 at 4 06 29 PM" src="https://github.com/sagemath/sage/assets/8345221/382e6346-67b9-4273-9828-66de8402c0d7">

### Example code is now available in pure Python form

![tabs-animation](https://github.com/sagemath/sage/assets/8345221/9085b1c8-52d9-477c-81f4-6f8e8a52539a)

[#37083](https://github.com/sagemath/sage/pull/37083)

### Package list by category

The package lists in the Reference Manual have been reorganized by categories. [#37315](https://github.com/sagemath/sage/pull/37315)

| Standard packages | Optional Packages | Experimental Packages |
| :---------------- | :---------------- | :-------------------- |
| [Mathematics](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#mathematics) | [Mathematics](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id1) | [Mathematics](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id4)
| [Front-end, graphics, document preparation](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#front-end-graphics-document-preparation) | [Front-end, graphics, document preparation](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id2) | |
| [Other dependencies](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#other-dependencies) | [Other dependencies](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id3) | [Other dependencies](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id5) |

The [dependency graph](https://github.com/sagemath/sage/network/dependencies) and SBOM provided by GitHub for SageMath now includes all Python packages that Sage uses. [#36999](https://github.com/sagemath/sage/pull/36999)

### Translations

Greek [#37198](https://github.com/sagemath/sage/pull/37198)

## New developer tools

Please read our [updated Sage Developer Guide](https://deploy-livedoc--sagemath.netlify.app/html/en/developer/index.html). [#30201](https://github.com/sagemath/sage/issues/30201) [#37399](https://github.com/sagemath/sage/pull/37399) [#37401](https://github.com/sagemath/sage/pull/37401)  [#37444](https://github.com/sagemath/sage/pull/37444) [#37485](https://github.com/sagemath/sage/pull/37485) [#37487](https://github.com/sagemath/sage/pull/37487) [#37508](https://github.com/sagemath/sage/pull/37508)

### Linking to external package documentation

[#37598](https://github.com/sagemath/sage/pull/37598)

[#37575](https://github.com/sagemath/sage/pull/37575)

Linking to Sage repository files: [#37546](https://github.com/sagemath/sage/pull/37546)

### Modularization changes

Guided by the technical constraints outlined in the June 2023 sage-devel post [Modularization project: IV. The rules](https://groups.google.com/g/sage-devel/c/ozh-7ZZ848s), we define distribution packages (pip-installable packages) **sagemath-{brial, combinat, eclib, flint, gap, giac, glpk, graphs, groups, homfly, lcalc, libbraiding, libecm, linbox, modules, mpmath, ntl, pari, plot, polyhedra, schemes, singular, standard-no-symbolics, symbolics}**.

Most source files of the Sage library now carry `# sage_setup: distribution` directives, which indicate which distribution package will ship this source file. [#36964](https://github.com/sagemath/sage/pull/36964)

As most of the tests of the Sage library are doctests that refer to the bindings in the `sage.all` namespace, we have created files that provide the top level namespaces for doctesting the modularized distribution packages. [#36676](https://github.com/sagemath/sage/pull/36676)

For example, the namespace package `sage.misc` is filled by modules from several distribution packages, so we use modules named:
- [src/sage/misc/all__sagemath_environment.py](https://github.com/sagemath/sage/blob/develop/src/sage/misc/all__sagemath_environment.py)
- [src/sage/misc/all__sagemath_objects.py](https://github.com/sagemath/sage/blob/develop/src/sage/misc/all__sagemath_objects.py)
- [src/sage/misc/all__sagemath_repl.py](https://github.com/sagemath/sage/blob/develop/src/sage/misc/all__sagemath_repl.py)
- etc.

The file `src/sage/misc/all.py` imports `*` from these modules.

See the Developer Guide section on [modularized doctesting](https://doc.sagemath.org/html/en/developer/packaging_sage_library.html#testing-distribution-packages) for more information.

## Modernized package metadata

[#36951](https://github.com/sagemath/sage/pull/36951)

## Package upgrades, configuration changes, porting

NTL has been upgraded from 11.4.3 to 11.5.1. [#37251](https://github.com/sagemath/sage/pull/37251) 

SciPy has been upgrade to 1.12 ([release notes](https://scipy.github.io/devdocs/release/1.12.0-notes.html)). [#37266](https://github.com/sagemath/sage/pull/37266)

cypari2 2.1.5, memory_allocator 0.1.4 [#37665](https://github.com/sagemath/sage/pull/37665)

The new optional package [python_flint](https://github.com/flintlib/python-flint) provides alternative bindings to the FLINT library. We have added it as preparation for an upgrade of SymPy. [https://github.com/sagemath/sage/pull/37224](#37224)

PySCIPOpt [#37392](https://github.com/sagemath/sage/pull/37392)

The polynomial system solver msolve has been upgraded from 0.5.0 to 0.6.5. [#37673](https://github.com/sagemath/sage/pull/37673)

gnumake_tokenpool [#37498](https://github.com/sagemath/sage/pull/37498)

jupyter-sphinx 0.5.3. [#37637](https://github.com/sagemath/sage/pull/37637)

For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_develop


## Availability of Sage 10.4 and installation help

The Sage 10.4 release cycle started in March 2024. The first development release, 10.4.beta0, was tagged on 2024-03-25. The current development release is 10.4.beta3, tagged on 2024-04-12.

**Please read our updated [Sage Installation Guide](https://deploy-livedoc--sagemath.netlify.app/html/en/installation/index.html).** [#37184](https://github.com/sagemath/sage/pull/37184) [#37309](https://github.com/sagemath/sage/pull/37309) [#37411](https://github.com/sagemath/sage/pull/37411)

### Sources

The source code is available in the [Sage GitHub repository](https://github.com/sagemath/sage/tree/develop).

Sage builds successfully on the following platforms:
* **Linux 64-bit** (x86_64)
  * **ubuntu**-{[xenial](https://launchpad.net/ubuntu/xenial)-toolchain-gcc_9, [bionic](https://launchpad.net/ubuntu/bionic)-gcc_8, [focal](https://launchpad.net/ubuntu/focal), [jammy](https://launchpad.net/ubuntu/jammy),  [lunar](https://launchpad.net/ubuntu/lunar), [mantic](https://launchpad.net/ubuntu/mantic)} 
  * **debian**-{[buster](https://wiki.debian.org/DebianBuster)-gcc_spkg, [bullseye](https://wiki.debian.org/DebianBullseye), [bookworm](https://wiki.debian.org/DebianBookworm), [trixie](https://wiki.debian.org/DebianTrixie), [sid](https://wiki.debian.org/DebianUnstable)}
  * **linuxmint**-{[20.1](https://www.linuxmint.com/rel_ulyssa_cinnamon_whatsnew.php), [20.2](https://linuxmint.com/rel_uma_cinnamon.php), [21](https://linuxmint.com/rel_vanessa_cinnamon.php), [21.1](https://www.linuxmint.com/rel_vera_cinnamon_whatsnew.php), [21.2](https://www.linuxmint.com/rel_victoria_cinnamon_whatsnew.php)}
  * **fedora**-{[30](https://docs.fedoraproject.org/en-US/fedora/f30/release-notes/), [31](https://docs.fedoraproject.org/en-US/fedora/f31/release-notes/), [32](https://docs.fedoraproject.org/en-US/fedora/f32/release-notes/), [33](https://docs.fedoraproject.org/en-US/fedora/f33/release-notes/), [34](https://docs.fedoraproject.org/en-US/fedora/f34/release-notes/), [35](https://docs.fedoraproject.org/en-US/fedora/f35/release-notes/), [36](https://docs.fedoraproject.org/en-US/fedora/f36/release-notes/), [37](https://docs.fedoraproject.org/en-US/fedora/f37/release-notes/), [38](https://docs.fedoraproject.org/en-US/fedora/f38/release-notes/), [39](https://fedoraproject.org/wiki/Releases/39/ChangeSet)}
  * **centos**-{7-devtoolset-gcc_11, [stream-8](https://www.centos.org/centos-stream/)-python3.9, [stream-9](https://www.centos.org/centos-stream/)-python3.9}
  * **archlinux**
  * **gentoo**
  * **opensuse**-{[15.5](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.5/)-gcc_11-python3.11, [tumbleweed](https://get.opensuse.org/tumbleweed/)}
* **Linux 32-bit** (i386/i686)
  * **ubuntu**-bionic-gcc_8
  * **debian**-bullseye
* **macOS (Intel)** (x86_64) - with [Homebrew](https://brew.sh/) or without
  * macOS 11.x (Big Sur)
  * macOS 12.x (Monterey)
  * macOS 13.x (Ventura)
  * macOS 14.x (Sonoma)
* **macOS (Apple Silicon, M1/M2)**  - with [Homebrew](https://brew.sh/) or without
  * Make sure that `/usr/local` does not contain an old copy of homebrew (or other software) for x86_64 that you may have copied from an old machine. Homebrew for the M1/M2 is installed in `/opt/homebrew`, not `/usr/local`.
  * Be sure to follow the [README](https://github.com/sagemath/sage/blob/develop/README.md) and the instructions that the `./configure` command issues regarding the installation of system packages from Homebrew or conda.

You can also [build Sage on top of conda-forge](https://doc.sagemath.org/html/en/installation/conda.html) on Linux and macOS.

**Sage 10.x does not support Cygwin; use Windows Subsystem for Linux instead.** The support code for Cygwin was removed in the Sage 10.3 development cycle. Users on Windows 10 and 11 should migrate to using [WSL as described in our installation guide](https://doc.sagemath.org/html/en/installation//index.html#windows). A convenient way to use such an installation of Sage is via VS Code's Dev Containers or WSL remote.

Support of `ubuntu-trusty` has been dropped, as the platform has reached its end of life. [#37351](https://github.com/sagemath/sage/pull/37351)

### Known problems and workarounds

On ubuntu-mantic, the Maxima package may fail to build when system ECL is in use. Workaround: Use `./configure --without-system-ecl` [#36672](https://github.com/sagemath/sage/issues/36672)

OpenJPEG 2.5.1 is broken and leads to a build failure in Pillow. Upgrade OpenJPEG to 2.5.2 or use [#37505](https://github.com/sagemath/sage/pull/37505) as a workaround.

No latex display in the Jupyter notebook when offline. Workaround: Use `./sage -pip uninstall jupyterlab-mathjax2`. [#36914](https://github.com/sagemath/sage/issues/36914)

### Help

See [README.md](https://github.com/sagemath/sage/blob/develop/README.md) in the source distribution for installation instructions.

Visit [sage-support](https://groups.google.com/forum/#!forum/sage-support) for installation help.


## More details

* [GitHub issues/PRs with milestone 10.4](https://github.com/sagemath/sage/milestone/156)

* [Diff from 10.3](https://github.com/sagemath/sage/compare/10.3...develop#files_bucket)
