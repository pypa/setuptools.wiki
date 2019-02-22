## Overview:

Thank you for participating in this `setuptools` sprint event. In addition to the issues on the issue tracker (which have been organized by labels), other general improvements - particularly to the documentation, build and test - would be very useful.

## Useful information
- Project board: https://github.com/orgs/pypa/projects/2
- [Contributor's Guide for Setuptools](https://setuptools.readthedocs.io/en/latest/developer-guide.html)
- [A short presentation from the 2018 PyPA Sprint](https://pganssle-talks.github.io/pypa-sprint-2018/#/) - This has useful information about using git and finding issues
- [A recent three-part series on Python packaging by Bernat Gabor](https://www.bernat.tech/pep-517-and-python-packaging/) - This is very thorough and should get you a sense of where packaging is and where it's going
- [Creating a commit with multiple authors](https://help.github.com/articles/creating-a-commit-with-multiple-authors/)

## Useful labels:

- [good first issue](https://github.com/pypa/setuptools/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) - These are small, well-scoped issues that would be good for a first time contributor
- [Needs Implementation](https://github.com/pypa/setuptools/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22+label%3A%22Needs+Implementation%22) - These are issues where it is already known what needs to be done and it just needs to be implemented.
- [help wanted](https://github.com/pypa/setuptools/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) - All issues where we are looking for help.

## Highlighted issues
There are a few issues that would be great to get done, and are pretty meaty:

1. [Document all supported keywords](https://github.com/pypa/setuptools/issues/1700) (#1700) - This is a pretty major refactoring of the documentation, you may want to work on a team for this.
2. [Add mechanism for side-by-side comparison of setup.py and its equivalent setup.cfg](https://github.com/pypa/setuptools/issues/1699) (#1699) - Another fairly major undertaking
3. [Add mechanism to update vendored dependencies automatically](https://github.com/pypa/setuptools/issues/1696) (#1696)


## General (no issue) improvements
We also welcome other general improvements for which there is no specific issue. The biggest "unstructured" improvements to be made are around test coverage and documentation.

### Test coverage
The easiest thing to do to improve the testing is adding more tests to get our coverage to 100%. This can be done by navigating through the [codecov coverage report](https://codecov.io/gh/pypa/setuptools) and finding lines untouched by the current test suite. It is acceptable to use `# pragma: nocover` sparingly, for things where it is more trouble than it's worth to test them. If in doubt about when to do this, please ask.

The biggest principle of adding tests is *only test the public interface*! That means that you should never use a private function / method / attribute in a test - private functions and methods are those that do not appear in the module's `__all__` (if it has one), or those starting with an underscore. Hit these functions by calling the functions that call them instead.

### Documentation
The documentation for `setuptools` is in *very* rough shape. It is super out of date in many ways. There are many [issues tagged documentation](https://github.com/pypa/setuptools/issues?q=is%3Aopen+is%3Aissue+label%3Adocumentation) that you can take on. Some of which, like #1700, are indeed very meaty.

Another possible workflow for finding issues with the `setuptools` documentation is to navigate to [the documentation](https://setuptools.readthedocs.io/en/latest/) and try to get a sense for what the module does, what it is capable of and how it works. If you are confused or find it hard to navigate, take note of this and see if it can be improved.

You can also try reading through the source code and, if you are confused about how you would use one of the features you find there, try to find it in the documentation. Note anything missing.

## Useful links:

- [Github](https://github.com/pypa/setuptools)
- [Documentation](https://setuptools.readthedocs.io/en/latest/)
- [Project board](https://github.com/orgs/pypa/projects/2)
- [Gitter](https://gitter.im/pypa/setuptools)