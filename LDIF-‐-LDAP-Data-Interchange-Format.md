LDIF is a text format of LDAP data that is a standard and human friendly method to represent data. Its commonly used when importing or exporting data. Although the syntax may appear similar to other data standards like XML or JSON, its typically only used when dealing with LDAP.

# Syntax
* Comments start with #
* Each entry is listed starting with its dn followed by the optional change indicator and its attributes in name value pairs.
* If the attribute value contains any of the following characters, base64 encoding is mandatory. Otherwise base64 encoding is optional. Encoded values are indicated by a double colon after the attribute name. 
  * begins with a space
  * begins with a colon
  * begins with a less-than
  * includes a carriage-return or line-break
  * includes the ASCII null
  * includes non ASCII data
* A line that starts with a space is used to indicate a continuation of the previous line
* Possible changetype values
  * add
  * delete
  * modify
  * moddn
* changetype modify sub operation values
  * add
  * delete
  * replace
  * increment
* A line with only a single dash will indicate additional changes for modify changetypes

The best way to understand is with examples.

# Basic Example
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

# Delete an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: delete
```

# Add an entry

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
* If the entry already exist, this will produce an error when importing.

# Modify / Replace a single attribute of an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
replace: description
description: The new description for Aggy
```

* If the entry already has a description, it will be replaced.

# Modify / Replace multiple attributes of an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
replace: description
description: The new description for Aggy
-
replace: userPassword
userPassword: NewSecret123
```

# Modify / Add multiple attribute values of an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
add: description
description: The new description for Aggy
description: Yet another description for Aggy
```

* If the entry already has a description, it will be left and the two new values will be added.

# Modify / Delete a value(s) from an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
delete: description
description: The new description for Aggy
```

* Only this value will be removed leaving any existing value alone.

# Modify / Replace a single long attribute value of an entry

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
replace: description
description: This is a really long value that will wrap
 around multiple lines.
```

# Modify / Replace a single base64 encoded value

```
# decoded value is
# <this is user.100 description>
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
replace: description
description:: PHRoaXMgaXMgdXNlci4xMDAgZGVzY3JpcHRpb24+
```

# Modify / Increment

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: modify
increment: ticketcount
```

# Moddn renaming an entry's dn

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: moddn
newrdn: uid=user.100-admin
deleteoldrdn: 0
```

* `deleteoldrdn: 0` indicates to not remove the old rdn.
* `deleteoldrdn: 1` indicates to remove the old rdn. In this case, the uid value of user.100 would also be removed from the entry.

# Moddn moving entry to another parent branch

```
dn: uid=user.100,ou=support,ou=People,dc=example,dc=com
changetype: moddn
newrdn: uid=user.100-admin
deleteoldrdn: 0
newsuperior: ou=admins,ou=People,dc=example,dc=com
```

* newsuperior supplies the new parent branch