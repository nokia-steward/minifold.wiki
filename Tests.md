# Requirements

Install pytest for Python 3:
* Debian:

```sh
apt-get update
apt-get install python3-pytest
```

# Running tests

To run a single test, say `test_select.py`:

```sh
cd tests
pytest-3 test_select.py # Or directly ./test_select.py
```

To run all tests:
```sh
cd tests
pytest-3
```