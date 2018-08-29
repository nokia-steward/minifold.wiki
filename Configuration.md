# Configuration

The configuration is stored in `~/.minifoldrc`. It allows to change the default behavior of minifold, for instance to specify the DBLP and HAL server to contact.

Creating this file is usually not required, since minifold use reasonable default values.

'''Template:'''

```
[ldap]
dn_user   = ou=users,dc=MY_FIRM,dc=fr
dn_groups = ou=groups,dc=MY_FIRM,dc=fr
host     = MY_LDAP_HOSTNAME
username = uid=MY_LDAP_UID,ou=users,dc=MY_FIRM,dc=fr 
password = MY_LDAP_PASSWORD
 
[dblp]
url = http://dblp.dagstuhl.de/search
#url = http://dblp.uni-trier.de/search
 
[hal]
url = https://api.archives-ouvertes.fr/search
 
[twitter]
id                  = MY_TWITTTER_ACCOUNT
consumer_key        = MY_CONSUMER_KEY
consumer_secret     = MY_CONSUMER_SECRET
access_token        = MY_ACCESS_TOKEN
access_token_secret = MY_ACCESS_TOKEN_SECRET
```

**Note**
* Each section can only have a single key. For instance you cannot define "url" several times in [hal].
* Do not surround value with quotes or double quotes!