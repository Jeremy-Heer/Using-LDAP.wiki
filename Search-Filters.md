## Filters Types

| Type | Example | Description |
|------|---------|-------------|
|Presence|(objectClass=*)|Matches anything that has a value for the given property. In this case, objectClass exist on all objects and will match everything.|
|Presence|(mail=*)|Matches anything with a mail value|
|Equality|(objectClass=inetOrgPerson)|Matches all inetOrgPerson objects. The typical class used for user type objects.|
|Equality|(l=Springfield)|Matches any object with the l (location), value of Springfield|
|Greater Or Equal| (modifyTimestamp>=20240611110026.613Z)|Matches any object with a modifyTimestamp greater or equal the given value|
|Less Or Equal| (modifyTimestamp<=20240611110026.613Z)|Matches any object with a modifyTimestamp greater or equal the given value|
|Substring|(street=*Washington Street)|Matches any object with a street that ends with 'Washington Street'|
|Substring|(givenName=A*)|Matches any object with a givenName that begins with A|
|Substring|(givenName=A*a)|Matches any object that begins with A and ends with a|
|And|(&(givenName=Alia)(st=OH))|Matches objects with givenName of Alia and the st of OH|
|And|(&(objectClass=inetOrgPerson)(l=Rockford))|Matches inetOrgPerson objects with l of Rockford|
|Or|(\|(l=Saint Joseph)(l=Providence))|Matches l with 'Saint Joseph' or l of Providence|
|Or|(\|(objectclass=domain)(objectClass=organizationalUnit))|Matches objectsClasses of domain or organizationalUnit|
|Not|(!(l=Springfield))|Matches objects that don't have l with a value of Springfield|
|Not|(!(objectClass=inetOrgPerson))|Matches objects that are not of objectClass inetOrgPerson|

## String Escaping
| Character | Required Escape Sequence |
|-----------|--------------------------|
|`null`|\00|
|`(`|\28|
|`)`|\29|
|`*`|\2a|
|`\`|\5c|

For example. To match a description with this value stored as '`backslash (\) and  asterisk (*)`'. One would need to use this search filter: '`(description=backslash \28\5c\29 and  asterisk \28\2a\29)`'

## Extensible match Filters

* Limit by OU
`(&(ou:dn:=people)(uid=user.0))`

* Case exact match
`(sn:2.5.13.5:=amar)`

* Case ignore match
`(sn:2.5.13.2:=amar)`

* Any attribute for the given value
`(:caseIgnoreMatch:=Dayton)`

* last login time more recent than 13 weeks
`(lastLoginTime: 1.3.6.1.4.1.26027.1.4.5:=-13w)`

* last login time equal to this year
`(ds-last-login-time:1.3.6.1.4.1.26027.1.4.7:=2024)`

* relativeTimeOrderingMatch.gt
`(pwdExpirationTime:1.3.6.1.4.1.26027.1.4.5:=5d)`

* relativeTimeOrderingMatch.lt
`(ds-last-login-time:1.3.6.1.4.1.26027.1.4.6:=-4w)`

* partialDateAndTimeMatchingRule
`(ds-last-login-time:1.3.6.1.4.1.26027.1.4.7:=2020)`


