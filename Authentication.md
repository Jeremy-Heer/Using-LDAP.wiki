Before you can perform any LDAP operation, you must establish a connection to the LDAP server. There are several types of authentication supported. The types allowed will depend on the LDAP server and how it has been configured. The most common forms of authentication.

* Anonymous or no authentication. An empty bind DN or password is an anonymous authentication attempt.
* Simple. A Bind DN and password is sent over the network. Unless you're in an isolated lab, always make sure your simple binds are encrypted with TLS.
* SASL. There are several types of SASL authentication. The most common are:
  * GSSAPI - Kerberos
  * External - A mutual TLS connection that identifies the client with their certificate.

### Authentication with Apache Directory Studio

Highlight the ApacheDS connection, right click and choose properties. On the Authentication tab of the connection object is the Bind DN and password. LDAP browsers will maintain an open connection. This way, you can perform many operations reusing the same authenticated connection.

### Authentication with ldapsearch

In the ldapsearch command line, the -D and the -w switches represent the Bind DN and password. After the search result is returned, the connection is closed. The authenticated connection will not be reused with your next search.