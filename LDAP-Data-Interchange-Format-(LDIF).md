LDIF is a text format of LDAP data that is a standard and human friendly method to represent data. Its commonly used when importing or exporting data. Although the syntax may appear similar to other data standards like XML or JSON, its typically only used when dealing with LDAP.

# Syntax
* Comments start with #
* Each entry is listed starting with its dn followed by the optional change indicator and its attributes in name value pairs.

The best way to understand is with examples.

## Example 1.
```
# entry for Aggy
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Aggy Ahad
sn: Ahad
uid: user.100
userPassword:: e1NTSEF9QXVmNERHZTRBKzBYYkl0b09seFg0NzNNTlI4ZDI3a1A5T1FlT0E9P
 Q==

# entry for Agna
dn: uid=user.101,ou=support,ou=People,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Agna Ahdieh
sn: Ahdieh
uid: user.101
userPassword:: e1NTSEF9Y21xeTZ4OFNPWDZsM0xNNWQwTlAyOHpTTWM3TDhTcEE1T1VoVlE9P
 Q==


```

* Multiple entries separated by an empty line
* If comments are used, they are on their own line outside the entry and begin with a #
* The first row of an entry is always the dn
* No changetype is specified in this example
* Attributes names and their values are represented on their own line. In the case of multiple values, multiple lines are used for the same attribute.
* Values can be base64 encoded. This is the case for the userPassword attribute.