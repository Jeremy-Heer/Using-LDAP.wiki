# Authentication

Before you can perform an LDAP search, you must establish a connection to the LDAP server. There are several types of authenticate supported. The types of allowed will depend on the LDAP server and how it has been configured. The most common forms of authentication.

* Anonymous or no authentication. An empty bind DN or password is an anonymous authentication attempt.
* Simple. A Bind DN and password is sent over the network. Unless you're in an isolated lab, always make sure your simple binds are encrypted with TLS.
* SASL. There are several types of SASL authentication. The most common are:
  * GSSAPI - Kerberos
  * External - A mutual TLS connection that identifies the client with their certificate.

### Authentication with Apache Directory Studio

Highlight the ApacheDS connection, right click and choose properties. On the Authentication tab of the connection object is the Bind DN and password.

### Authentication with ldapsearch

In the ldapsearch command line, the -D and the -w switches represent the Bind DN and password.

# Base

The search base instructs the LDAP server where to perform the search. If no base is provided, then the LDAP server will perform a search as the root of the LDAP tree.
* In Apache Directory Studio, the search base is defined in the search dialog.
* In the ldapsearch command line, the -b switch is the search base. Because we didn't provide one, this is the same as `-b ''`

# Scope

The search scope controls which objects under the search base to include in the search. Possible values:
* base - Only the entry specified in the search base is to be included in the search.
* one - Only the immediate children of the search base is to be included in the search. The base object itself is excluded.
* sub - All objects starting and **including the base** and flowing down and including all children are to be included in the search. The root DSE will not be included.
* children - Same as sub, but **excluding the base**.

Defining the Scope
* In Apache Directory Studio, the search base is defined in the search dialog.
* In the ldapsearch command line, the -s switch is the search scope. It defaults to sub.
# Filter

The basic search filter takes the form of `<attribute name> = <value>`. For example `(objectClass=*)` is a wild card type search all types of objects. Other examples:
* (sn=smith) - return objects with the 'sn' attribute equal to 'smith'
* more to come..

# Return Attributes
This is a list of attributes to return for each of the matching objects.

# Authorization
Authorization is not a component of the LDAP search. But it will impact the data being returned. Authorization is configured on the LDAP server and will determine what data the calling identity will have access to. Simply put, if you don't have access to an area on the LDAP server, this data will be omitted from your search results.