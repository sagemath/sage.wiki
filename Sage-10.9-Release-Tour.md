These are the work-in-progress release notes for the 10.9 release. Contributions are welcome! 

For the current stable version, see the [Sage 10.8 Release Tour](https://github.com/sagemath/sage/wiki/Sage-10.8-Release-Tour).

### Pre-commit hook
We created a custom `pre-commit` hook (a bash script — `git-hooks/pre-commit`), designed to run automatically before every `git commit` attempt ([#39085](https://github.com/sagemath/sage/pull/39085/changes)). It uses `ruff`, `cython-lint`, and `clang-format` to locally check for formatting issues in `Python`, `Cython`, and `C` files, respectively. It also offers partial auto-formatting abilities (except for `Cython` files) when invoked with an appropriate flag. Developers who wish to activate it, can run
```bash
git config core.hooksPath git-hooks
```
When the `pre-commit` hook detects undesirable formatting, it outputs a message guiding the developer on how to proceed:
```
Error: Ill-formatted files staged for commit.
To view the issues, use 'git hook run pre-commit -- verbose'.
To attempt to auto-format the files, use 'git hook run pre-commit -- in-place'.
To avoid these pre-commit checks, use 'git commit --no-verify'.
```