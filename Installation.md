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
git clone gitolite3@atlantic.enst.fr:minifold
cd minifold
sudo python ./setup.py install
```