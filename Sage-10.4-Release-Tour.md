These are the work-in-progress release notes for the upcoming 10.4 release (2024). 
For the current stable version, see the [Sage 10.3 Release Tour](https://github.com/sagemath/sage/wiki/Sage-10.3-Release-Tour) (March 2024).

## Documentation

### Example code is now available in pure Python form

![](https://private-user-images.githubusercontent.com/8345221/297650828-4252ae92-eeb7-417a-ba24-c141726f714d.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE0MTI5MDgsIm5iZiI6MTcxMTQxMjYwOCwicGF0aCI6Ii84MzQ1MjIxLzI5NzY1MDgyOC00MjUyYWU5Mi1lZWI3LTQxN2EtYmEyNC1jMTQxNzI2ZjcxNGQuZ2lmP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDMyNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAzMjZUMDAyMzI4WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9YzE3NDRhYzVhYjc2YjgwODMxZjY3ODVmMDA0N2FhNTY5NmIyYzAxMzFmODg3YTE4ZmJlMTE0OTJkODJlNTBhNSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.F5tJBH_MMF1WZLfUl4U0sGYx24DEP_DPu2ZIwVGrIHM)
[#37083](https://github.com/sagemath/sage/pull/37083)

### Package list by category

The package lists in the Reference Manual have been reorganized by categories. [#37315](https://github.com/sagemath/sage/pull/37315)

Standard packages:
- [Mathematics](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#mathematics)
- [Front-end, graphics, document preparation](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#front-end-graphics-document-preparation)
- [Other dependencies](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#other-dependencies)

Optional Packages:
- [Mathematics](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id1)
- [Front-end, graphics, document preparation](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id2)
- [Other dependencies](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id3)

Experimental Packages:
- [Mathematics](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id4)
- [Other dependencies](https://deploy-livedoc--sagemath.netlify.app/html/en/reference/spkg/#id5)

### Translations

Greek [#37198](https://github.com/sagemath/sage/pull/37198)

## New developer tools

Please read our [updated Sage Developer Guide](https://deploy-livedoc--sagemath.netlify.app/html/en/developer/index.html). [#30201](https://github.com/sagemath/sage/issues/30201)

## Package upgrades, configuration changes, porting

NTL has been upgraded from 11.4.3 to 11.5.1. [#37251](https://github.com/sagemath/sage/pull/37251) 

For a list of all packages and their versions, see
* https://repology.org/projects/?inrepo=sagemath_develop


## Availability of Sage 10.4 and installation help

The Sage 10.4 release cycle started in March 2024. The first development release, 10.4.beta0, was tagged on 2024-03-25.

**Please read our updated [Sage Installation Guide](https://deploy-livedoc--sagemath.netlify.app/html/en/installation/index.html).** [#37184](https://github.com/sagemath/sage/pull/37184) [#37309](https://github.com/sagemath/sage/pull/37309)

### Sources

The source code is available in the [Sage GitHub repository](https://github.com/sagemath/sage/tree/develop).

Sage builds successfully on the following platforms:
* **Linux 64-bit** (x86_64)
  * **ubuntu**-{[trusty](https://launchpad.net/ubuntu/trusty)-toolchain-gcc_9, [xenial](https://launchpad.net/ubuntu/xenial)-toolchain-gcc_9, [bionic](https://launchpad.net/ubuntu/bionic)-gcc_8, [focal](https://launchpad.net/ubuntu/focal), [jammy](https://launchpad.net/ubuntu/jammy),  [lunar](https://launchpad.net/ubuntu/lunar), [mantic](https://launchpad.net/ubuntu/mantic)} 
  * **debian**-{[buster](https://wiki.debian.org/DebianBuster)-gcc_spkg, [bullseye](https://wiki.debian.org/DebianBullseye), [bookworm](https://wiki.debian.org/DebianBookworm), [trixie](https://wiki.debian.org/DebianTrixie), [sid](https://wiki.debian.org/DebianUnstable)}
  * **linuxmint**-{[20.1](https://www.linuxmint.com/rel_ulyssa_cinnamon_whatsnew.php), [20.2](https://linuxmint.com/rel_uma_cinnamon.php), [21](https://linuxmint.com/rel_vanessa_cinnamon.php), [21.1](https://www.linuxmint.com/rel_vera_cinnamon_whatsnew.php), [21.2](https://www.linuxmint.com/rel_victoria_cinnamon_whatsnew.php)}
  * **fedora**-{[30](https://docs.fedoraproject.org/en-US/fedora/f30/release-notes/), [31](https://docs.fedoraproject.org/en-US/fedora/f31/release-notes/), [32](https://docs.fedoraproject.org/en-US/fedora/f32/release-notes/), [33](https://docs.fedoraproject.org/en-US/fedora/f33/release-notes/), [34](https://docs.fedoraproject.org/en-US/fedora/f34/release-notes/), [35](https://docs.fedoraproject.org/en-US/fedora/f35/release-notes/), [36](https://docs.fedoraproject.org/en-US/fedora/f36/release-notes/), [37](https://docs.fedoraproject.org/en-US/fedora/f37/release-notes/), [38](https://docs.fedoraproject.org/en-US/fedora/f38/release-notes/), [39](https://fedoraproject.org/wiki/Releases/39/ChangeSet)}
  * **centos**-{7-devtoolset-gcc_11, [stream-8](https://www.centos.org/centos-stream/)-python3.9, [stream-9](https://www.centos.org/centos-stream/)-python3.9}
  * **archlinux**
  * **gentoo**
  * **opensuse**-{[15.3](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.3/)-gcc_11-python3.9, [15.4](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.4/)-gcc_11-python3.10, [15.5](https://doc.opensuse.org/release-notes/x86_64/openSUSE/Leap/15.5/)-gcc_11-python3.11, [tumbleweed](https://get.opensuse.org/tumbleweed/)}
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


### Known problems and workarounds

On macOS with the newest Xcode Command Line Tools (`gcc --version` shows "Apple clang version 15.0.0 (clang-1500.3.9.4)"), the Sage library fails to build. Workaround: Use [#37646](https://github.com/sagemath/sage/pull/37646)

On ubuntu-mantic, the Maxima package may fail to build when system ECL is in use. Workaround: Use `./configure --without-system-ecl` [#36672](https://github.com/sagemath/sage/issues/36672)

OpenJPEG 2.5.1 is broken and leads to a build failure in Pillow. Upgrade OpenJPEG to 2.5.2 or use [#37505](https://github.com/sagemath/sage/pull/37505) as a workaround.

No latex display in the Jupyter notebook when offline. Workaround: Use `./sage -pip uninstall jupyterlab-mathjax2`. [#36914](https://github.com/sagemath/sage/issues/36914)

### Help

See [README.md](https://github.com/sagemath/sage/blob/develop/README.md) in the source distribution for installation instructions.

Visit [sage-support](https://groups.google.com/forum/#!forum/sage-support) for installation help.


## More details

* [GitHub issues/PRs with milestone 10.4](https://github.com/sagemath/sage/milestone/156)

* [Diff from 10.3](https://github.com/sagemath/sage/compare/10.3...develop#files_bucket)
