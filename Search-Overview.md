# Authentication

Before you can perform an LDAP search, you must establish a connection to the LDAP server. There are several types of authentication supported. The types allowed will depend on the LDAP server and how it has been configured. The most common forms of authentication.

* Anonymous or no authentication. An empty bind DN or password is an anonymous authentication attempt.
* Simple. A Bind DN and password is sent over the network. Unless you're in an isolated lab, always make sure your simple binds are encrypted with TLS.
* SASL. There are several types of SASL authentication. The most common are:
  * GSSAPI - Kerberos
  * External - A mutual TLS connection that identifies the client with their certificate.

### Authentication with Apache Directory Studio

Highlight the ApacheDS connection, right click and choose properties. On the Authentication tab of the connection object is the Bind DN and password. LDAP browsers will maintain an open connection. This way, you can perform many operations reusing the same authenticated connection.

### Authentication with ldapsearch

In the ldapsearch command line, the -D and the -w switches represent the Bind DN and password. After the search result is returned, the connection is closed. The authenticated connection will not be reused with your next search.

# Branch Based Inclusion
As has been described previously, LDAP is represented in a tree like structure. When performing searches, we can include only the branches relevant to our search requirements. This is achieved with the base and scope values. This is especially important for large LDAP databases. Needlessly including too much of the LDAP structure is a waste of resources and can severely impact the performance of the LDAP server.

## Base

The search base instructs the LDAP server where to start the search. The search starts at the base and moves down until the scope limit is reached. If no base is provided, then the LDAP server will perform a search as the root of the LDAP tree.
* In Apache Directory Studio, the search base is defined in the search dialog.
* In the ldapsearch command line, the -b switch is the search base. Because we didn't provide one, this is the same as `-b ''`

## Scope

The search scope controls how far down into the base to search. Possible values:
* base - Only the entry specified in the search base is to be included in the search.
* one - Only the immediate children of the search base is to be included in the search. The base object itself is excluded.
* sub - All objects starting and **including the base** and flowing down and including all children are to be included in the search. The root DSE will not be included.
* children - Same as sub, but **excluding the base**.

Defining the Scope
* In Apache Directory Studio, the search base is defined in the search dialog.
* In the ldapsearch command line, the -s switch is the search scope. It defaults to sub.

### Base Scope
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/BaseScope.jpg)

### One Scope
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/OneScope.jpg)

### Sub Scope
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/SubScope.jpg)

# Filter

The basic search filter takes the form of `<attribute name> = <value>`. For example `(objectClass=*)` is a wild card type search all types of objects. After the base and scope determine what objects based on location in the LDAP tree to include, the filter further refines the search based on properties of the objects. Other examples:
* (sn=smith) - return objects with the 'sn' attribute equal to 'smith'
* (l=Albuquerque) - return objects with a l (location) equal to Albuquerque
* (uid=user.2*) - return objects that have a uid value starting with user.2
* Search filters will be discussed in more detail later.

# Return Attributes
This is a list of attributes to return for each of the matching objects.

# Authorization
Authorization is not a component of the LDAP search. But it will impact the data being returned. Authorization is configured on the LDAP server and will determine what data the calling identity will have access to. Simply put, if you don't have access to an area on the LDAP server, this data will be omitted from your search results. Keep this in mind if your not getting back the data your expecting.

