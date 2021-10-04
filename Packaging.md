# PyPI
## Pre-requisites

1. Install the packages needed to interact with [PyPI](https://pypi.org/). For example, under Debian-based distribution, run:

```sh
sudo apt update
sudo apt install python3-twine
```

2. Assuming you're involved in this package, configure your ``~/.pypirc`` by providing your PyPI login and the appropriate token. For further details, see [this link](https://packaging.python.org/guides/distributing-packages-using-setuptools/#uploading-your-project-to-pypi).

```
[pypi]
username = your_pypi_login
password = pypi-xxxxxxxxxxxxxxxxxxxxxx
```

## Rebuild the package

Check the package and upload it:

```sh
python3 setup.py build sdist
twine check dist/*
twine upload dist/*
```

# Linux packages
## Pre-requisites

Install the packages needed to build ``.rpm`` and ``.deb`` packages:

- ``python3-setuptools``
- ``python3-stdeb`` for ``.deb`` packages
- ``rpm`` for ``.rpm`` packages

For example, under Debian-based distribution, run:

```sh
sudo apt update
sudo apt install python3-setuptools python3-stdeb rpm
```

## ``.rpm`` package

To build the ``.rpm`` package (in ``dist/``), run:

```sh
cd ~/git/minifold
python3 setup.py bdist_rpm
```

## ``.rpm`` package

To build the ``.deb`` package (in ``deb_dist/``), run:

```sh
python3 setup.py --command-packages=stdeb.command bdist_deb
```