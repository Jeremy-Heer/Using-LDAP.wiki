We will be using the embedded ApacheDS from Apache Directory Studio. Make sure the embedded ApacheDS is started (LDAP Servers tab) and you have opened its connection (Connections tab).

## New Search Dialog

The new search dialog can be opened in several ways.
* Right click anywhere inside the LDAP Browser tab
* Right click on an LDAP branch - New - New Search. This prepopulates the Search Base
* File - New - LDAP Browser - LDAP Search

## Sample Searches

The following will create sample searches to demonstrate different search controls.

### Full Subtree open filter

This will return everything under the dc=example,dc=com branch and return its location (l attribute).

| Field | Value |
|-------|-------|
|Search Name|Full|
|Search Base|dc=example,dc=com|
|Filter|(objectClass=*)|
|Scope|Subtree|
|Returning Attributes|l|

The results are displayed in the middle under a tab with the same name as the search (Full). Note the "Dn" and "l" column headers in the results are sortable.

### 


# Bind and Search with ldapsearch
Depending on where you're running ldapsearch, choose the appropriate option below. Or both if you like.
## ApacheDS running on Windows and ldapsearch running inside WSL.
WSL runs in a different virtualized network. We will need to use the IP address of your Windows machine as the LDAP server.
1. Open a Windows command prompt and type ipconfig. Note the IP address. This is the IP address to use for the LDAP server.
1. Open a WSL command prompt, type the following substituting your own Windows IP address and press enter.


`ldapsearch -x -H ldap://192.168.254.10:10389 -D 'uid=admin,ou=system' -w secret`
## ApacheDS and ldapsearch running on Linux
1. Open a command prompt and type the following.

`ldapsearch -x -H ldap://localhost:10389 -D 'uid=admin,ou=system' -w secret`

# The components of an LDAP Search

## Authentication

There are several ways to authenticate with LDAP. The types of authentication allowed will depend on the LDAP server and how it has been configured. The most common forms of authentication.

* Anonymous or no authentication. An empty bind DN or password is an anonymous authentication attempt.
* Simple. A Bind DN and password is sent over the network. Unless you're in an isolated lab, always make sure your simple binds are encrypted with TLS.
* SASL. There are several types of SASL authentication. The most common are:
  * GSSAPI - Kerberos
  * External - A mutual TLS connection that identifies the client with their certificate.

### Authentication with Apache Directory Studio

Highlight the ApacheDS connection, right click and choose properties. On the Authentication tab of the connection object is the Bind DN and password.

### Authentication with ldapsearch

In the ldapsearch command line, the -D and the -w switches represent the Bind DN and password.

## Search Base

The search base instructs the LDAP server where to perform the search. If no base is provided, then the LDAP server will perform a search as the root of the LDAP tree.
* In Apache Directory Studio, right click the saved search under the Searches object and choose properties.
* In the ldapsearch command line, the -b switch is the search base. Because we didn't provide one, this is the same as `-b ''`

## Search Scope

The search scope controls which objects under the search base to include in the search. Possible values:
* base - Only the entry specified in the search base is to be included in the search.
* one - Only the immediate children of the search base is to be included in the search. The base object itself is excluded.
* sub - All objects starting and **including the base** and flowing down and including all children are to be included in the search. The root DSE will not be included.
* children - Same as sub, but **excluding the base**.

## Search Filter

The basic search filter takes the form of <attribute name> = <value>. For example `(objectClass=*)` is a wild card type search all types of objects. Other examples:
* (sn=smith) - return objects with the 'sn' attribute equal to 'smith'
* more to come..

## The attributes to return
This is a list of attributes to return for each of the matching objects.