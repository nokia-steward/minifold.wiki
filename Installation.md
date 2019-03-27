# Install dependencies

Minifold requires Python 3.

To use all connectors, it is advised (but optional) to also install the following packages:

- ``python3-ldap3`` for LDAP connector;
- ``python3-pycountry``, ``python3-urllib``, ``python3-urllib3`` for HAL connector;
- ``python3-pycountry``, ``python3-urllib3``, ``python3-xmltodict`` for DBLP connector;
- ``python3-tweepy`` for Twitter connector.

## Debian, Ubuntu, etc.

.. code:: shell

  sudo apt-get update
  sudo apt-get install git python3 python3-pycountry python3-ldap3 python3-setuptools python3-urllib3 python3-tweepy python3-xmltodict


# Installation of minifold

.. code:: shell

  mkdir ~/git
  cd ~/git
  git clone https://github.com/nokia/minifold 
  cd minifold
  sudo python3 ./setup.py install

# Test

Check if you can import minifold from your Python3 interpreter.

.. code:: shell

  python3
  >>> import minifold
