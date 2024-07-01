# OpenLDAP Client Overview
The OpenLDAP client package contains command line LDAP utilities for Linux. Its maintained by the OpenLDAP project at [https://www.openldap.org/](https://www.openldap.org/). The OpenLDAP project provides the source and necessary files to compile and install. Most Linux distributions will have an OpenLDAP client package available in their software repository.

These are the most popular LDAP command line tools available.

# OpenLDAP Client Tools
More details for each of these can be found here-> [OpenLDAP Man Pages](https://www.openldap.org/software/man.cgi)

|Tool | Description|
|-----|-----|
|ldapadd | Adds entries into LDAP. Link to ldapmodify|
|ldapcompare | You provide an entry DN, an attribute name and value, ldapcompare will compare your data with what is stored in LDAP|
|ldapexop | Performs extended operations|
|ldapmodify | Modifies LDAP entries|
|ldapmodrdn | Renames or moves entries|
|ldappasswd | Change a password|
|ldapsearch | Perform searches|
|ldapurl | Helper utility to compose and decompose LDAP URLs|
|ldapvc | Verify LDAP credentials|
|ldapwhoami | Performs the LDAP "Who Ami I?" extended operation|


# OpenLDAP Client for Linux Install
* RedHat based systems the package is openldap-clients
  * sudo dnf install openldap-clients
* Ubuntu/Debian based system the package is ldap-utils
  * sudo apt-get install ldap-utils

# OpenLDAP Client for Windows Install
Installing the OpenLDAP client on Windows is a little more tricky. Again the OpenLDAP project only provides the source and files to compile and install. This is possible on Windows but most people are not comfortable doing so. You may find precompiled packages for Windows on the Internet. But this is a security risk. The follow section will use WSL Windows Subsystem for Linux. This way we can use a package provided by a Linux distribution.

1. Make sure you already have WSL installed. [https://learn.microsoft.com/en-us/windows/wsl/install](https://learn.microsoft.com/en-us/windows/wsl/install)
1. Launch wsl
1. sudo dnf install openldap-clients (RedHat based Linux)

or
1. sudo apt-get install ldap-utils (Ubuntu/Debian based Linux)
