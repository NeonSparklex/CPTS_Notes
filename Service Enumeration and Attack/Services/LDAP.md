//Under-Construction

Common Port: 389/636/3268/3269

Anonymous LDAP Enumeration:

Sometimes, LDAP is configured to allow anonymous user to enumerate it, if such is the case we can get a valid user list along with other domain information, which facilitate us perform other attack such as asrep-roast, password spraying etc.

Perform a base attribute enumeration:
```
ldapsearch -x -H ldap://<ip> -s base
```
Note down namingcontexts and dnsHostName**