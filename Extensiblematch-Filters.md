Limit by OU
`(&(ou:dn:=people)(uid=user.0))`

Case exact match
`(sn:2.5.13.5:=amar)`

Case ignore match
`(sn:2.5.13.2:=amar)`

Any attribute for the given value
`(:caseIgnoreMatch:=Dayton)`

last login time more recent than 13 weeks
`(lastLoginTime: 1.3.6.1.4.1.26027.1.4.5:=-13w)`
