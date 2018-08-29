# Install dependencies
## Debian, Ubuntu, etc.

```
sudo apt-get update
sudo apt-get install git python3 python3-urllib3 python3-pycountry python3-ldap3 python3-setuptools
```

# Installation of minifold

```
mkdir ~/git
cd ~/git
git clone https://github.com/nokia/minifold 
cd minifold
sudo python3 ./setup.py install
```

# Test

Check that you can import minifold from your Python3 interpreter.
```
python3
>>> import minifold
```
