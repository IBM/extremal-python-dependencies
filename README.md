[![Release](https://img.shields.io/pypi/v/extremal-python-dependencies.svg?label=Release)](https://github.com/IBM/extremal-python-dependencies/releases)
[![Python](https://img.shields.io/pypi/pyversions/extremal-python-dependencies?label=Python&logo=python)](https://www.python.org/)
[![License](https://img.shields.io/github/license/IBM/extremal-python-dependencies?label=License)](LICENSE.txt)
[![Downloads](https://img.shields.io/pypi/dm/extremal-python-dependencies.svg?label=Downloads)](https://pypi.org/project/extremal-python-dependencies/)
[![Tests](https://github.com/IBM/extremal-python-dependencies/actions/workflows/test_latest_versions.yml/badge.svg)](https://github.com/IBM/extremal-python-dependencies/actions/workflows/test_latest_versions.yml)
[![Coverage](https://coveralls.io/repos/github/IBM/extremal-python-dependencies/badge.svg?branch=main)](https://coveralls.io/github/IBM/extremal-python-dependencies?branch=main)

# extremal-python-dependencies

_A utility for installing extremal versions of dependencies for more robust testing._

Install extremal versions of package dependencies for more robust continuous integration testing, given a package that specifies its dependencies in a `pyproject.toml` file.

For instance, one might use this utility to install the minimum supported version of each dependency before a CI run.  Ensuring all tests then pass adds confidence that the code is indeed compatible with the full range of package versions it claims to be compatible with, helping to prevent users from encountering broken installs.

Another way to use this tool is to install development versions of certain packages.

This utility works with dependencies specified in a `pyproject.toml` file.  It modifies `pyproject.toml`, either by sending the transformed version to stdout (the default) or by modifying in place (which may be useful in CI scripts).

## Installation

```sh
pip install 'extremal-python-dependencies<2'
```

This project follows [semantic versioning](https://semver.org/), so constraining the install to the current major version picks up new features and bug fixes while shielding CI from breaking changes in a future 2.0 release.

## How to use

Each of the snippets below assumes `extremal-python-dependencies` has been installed as [above](#installation).

The following snippet modifies `pyproject.toml` in place to test with the minimum supported version of each direct dependency, under the minimum supported [tox](https://tox.wiki/) version (as specified by `minversion` in `tox.ini`).

```sh
pip install "tox==$(extremal-python-dependencies get-tox-minversion)"
extremal-python-dependencies pin-dependencies-to-minimum --inplace
tox -epy
```

The following snippet modifies `pyproject.toml` in place to test with the development version of one or more dependencies:

```sh
extremal-python-dependencies pin-dependencies \
    "qiskit @ git+https://github.com/Qiskit/qiskit.git" \
    "qiskit-ibm-runtime @ git+https://github.com/Qiskit/qiskit-ibm-runtime.git" \
    --inplace
tox -epy
```

Each of the above patterns can be used in a CI script.

## Caveats

- The minimum versions of all optional dependencies installed simultaneously must be compatible with each other.
- This tool does not set the minimum supported version of transitive dependencies.

## Similar tools

- [requirements-builder](https://requirements-builder.readthedocs.io/): builds requirements from a `setup.py` file instead of a `pyproject.toml` file
- [uv](https://docs.astral.sh/uv/)'s [`--resolution` strategies](https://docs.astral.sh/uv/concepts/resolution/#resolution-strategy): `lowest-direct` installs the lowest compatible versions of direct dependencies, while `lowest` extends this to transitive dependencies as well — addressing a [caveat](#caveats) of this tool. See [below](#comparison-with-uv) for how the two differ.

### Comparison with uv

`uv pip install --resolution lowest-direct` covers similar ground to `pin-dependencies-to-minimum`, and `uv pip install --override` covers similar ground to `pin-dependencies`.  As of uv 0.13, the minimum-version approaches differ in the following ways:

- **Build requirements:** `pin-dependencies-to-minimum` also pins `build-system.requires` to its minimum versions.  uv's resolution strategy does not apply to build requirements, which still resolve to their latest versions.
- **Strictness:** `pin-dependencies-to-minimum` turns each lower bound into an exact `==` pin, so the install fails if a declared minimum cannot be installed.  uv's `lowest-direct` instead selects the lowest version that resolves, which may be above the declared minimum.  In that case, the tests pass without having exercised the declared minimum.
- **Dependencies without a lower bound:** `pin-dependencies-to-minimum` leaves these unchanged, so they resolve to their latest versions.  uv's `lowest-direct` selects the oldest available release.
- **Transitive dependencies:** Neither `pin-dependencies-to-minimum` nor uv's `lowest-direct` lowers transitive dependencies, which resolve to their latest compatible versions.  uv's `lowest` strategy lowers them as well.  This tool has no equivalent.
