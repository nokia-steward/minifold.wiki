# Requirements

Install pytest for Python 3:
* Debian:

```sh
apt update
apt install python3-pytest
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