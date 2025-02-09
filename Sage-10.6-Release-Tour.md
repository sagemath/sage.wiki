These are the work-in-progress release notes for the upcoming 10.6 release. Contributions are welcome!

For the current stable version, see the [Sage 10.5 Release Tour](https://github.com/sagemath/sage/wiki/Sage-10.5-Release-Tour).

## Package upgrades

## Development tools

## LaTeX

* We now delay LaTeX feature tests (LuaLaTeX, XeTeX, etc.) as long as possible to avoid compiling LaTeX code when (for example) all you want to do is obtain the LaTeX representation of a matrix. As a side effect, the "engine" field of the LaTeX preferences dictionary now defaults to `None` rather than an engine name. [#39430](https://github.com/sagemath/sage/pull/39430)

## Modularization

## Deprecations

* The `sage.misc.latex.default_engine()` function is now deprecated. It is being removed from the public interface in favor of the internal `_default_engine()`. [#39430](https://github.com/sagemath/sage/pull/)

## Availability and installation help

The source code is available in the [Sage GitHub repository](https://github.com/sagemath/sage/tree/develop).

Sage builds successfully on the following platforms:

### Help

See [README.md](https://github.com/sagemath/sage/blob/develop/README.md) in the source distribution for installation instructions.

Visit [sage-support](https://groups.google.com/forum/#!forum/sage-support) for installation help.

## More details

* [GitHub issues/PRs with milestone 10.6](https://github.com/sagemath/sage/milestone/158)

* [Diff from 10.5](https://github.com/sagemath/sage/compare/10.5...develop#files_bucket)
