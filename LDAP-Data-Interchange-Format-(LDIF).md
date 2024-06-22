LDIF is a text format of LDAP data that is a standard and human friendly method to represent data. Its commonly used when importing or exporting data. Although the syntax may appear similar to other data standards like XML or JSON, its typically only used when dealing with LDAP.

# Syntax
* Comments start with #
* Each entry is listed starting with its dn followed by the optional change indicator and its attributes in name value pairs.
* If the attribute value contains any of the following characters, base64 encoding is mandatory. Otherwise base64 encoding is optional. Encoded values are indicated by a double colon after the attribute name. 
  * space
  * colon
  * less-than
  * carriage-return or line-break
  * null or non ASCII.
* A line that starts with a space is used to indicate a continuation of the previous line
* A line with only a single dash will indicate additional changes for modify changetypes

The best way to understand is with examples.

## Basic Example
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
* Attributes names and their values are represented on their own line. In the case of multiple values, multiple lines are used for the same attribute.
* userPassword is base64 encoded as indicated by the double colon.
* No changetype is specified in this example. It would be the second row if it existed.
* This is a typical example for data exported out of LDAP because it does not have a change type.

## Delete an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: delete
```

## Add an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: add
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Aggy Ahad
sn: Ahad
uid: user.100
userPassword: Secret123
```

## Modify a single attribute of an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
replace: description
description: The new description for Aggy
```

## Modify multiple attributes of an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
replace: description
description: The new description for Aggy
-
replace: userPassword
userPassword: NewSecret123
```

