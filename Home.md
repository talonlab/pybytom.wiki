[![Build Status](https://travis-ci.org/meherett/pybytom.svg?branch=master)](https://travis-ci.org/meherett/pybytom)
[![PyPI Version](https://img.shields.io/pypi/v/pybytom.svg?color=blue)](https://pypi.org/project/pybytom)
[![PyPI Licence](https://img.shields.io/pypi/l/pybytom?color=black)](https://pypi.org/project/pybytom)
[![Language grade: Python](https://img.shields.io/lgtm/grade/python/github/meherett/pybytom)](https://lgtm.com/projects/g/meherett/pybytom/context:python)
[![Total alerts](https://img.shields.io/lgtm/alerts/github/meherett/pybytom)](https://lgtm.com/projects/g/meherett/pybytom/alerts)
[![PyPI Python Version](https://img.shields.io/pypi/pyversions/pybytom?color=blue)](https://pypi.org/project/pybytom)
[![PyPI Wheel](https://img.shields.io/pypi/wheel/pybytom)](https://pypi.org/project/pybytom)
[![PyPI Status](https://img.shields.io/pypi/status/pybytom)](https://pypi.org/project/pybytom)
[![Last Commit](https://img.shields.io/github/last-commit/meherett/pybytom)](https://github.com/meherett/pybytom)
[![Release Date](https://img.shields.io/github/release-date/meherett/pybytom)](https://github.com/meherett/pybytom)
[![Coverage Status](https://coveralls.io/repos/github/meherett/pybytom/badge.svg?branch=master)](https://coveralls.io/github/meherett/pybytom?branch=master)

Python library with tools for Bytom blockchain.

## Installation

PIP to install shuttle globally. For Linux sudo may be required.

```
$ pip install pybytom
```

For the specific version

```
$ pip install pybytom==1.0.0
```

## Development

We welcome pull requests. To get started, just fork this repo, clone it locally, and run:

```
$ pip install -e .[tests] -r requirements.txt
```

## Testing

You can run the tests with:

```
$ pytest
```

Or use `tox` to run the complete suite against the full set of build targets, or pytest to run specific 
tests against a specific version of Python.

## License

Distributed under the [MIT](https://github.com/meherett/pybytom/blob/master/LICENSE) license. See ``LICENSE`` for more information.