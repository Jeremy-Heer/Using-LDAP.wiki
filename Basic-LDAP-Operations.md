We will be using the embedded ApacheDS from Apache Directory Studio. Make sure its started.
# Bind and Search with Apache Directory Studio
1. From the Connections tab, select the ApacheDS connection and click the Open Connection icon.
1. As you can see, from the LDAP Browser tab, you can now browse the LDAP tree.
1. Highlight **Root DSE** then right click and select new Search.
1. Accept the defaults in the Search dialog, and select **Search**

# Bind and Search with ldapsearch
Depending on where your running ldapsearch, choose the appropriate option below. Or both if you like.
## ApacheDS running on Windows and ldapsearch running inside WSL.
WSL runs in a different virtualized network. We will need to use the IP address of your Windows machine as the LDAP server.
1. Open a Windows command prompt and type ipconfig. Note the IP address. This is the IP address to use for the LDAP server.
1. Open a WSL command prompt, type the following substituting your own Windows IP address and press enter.


`ldapsearch -x -H ldap://192.168.254.10:10389 -D 'uid=admin,ou=system' -w secret`
## ApacheDS and ldapsearch running on Linux
1. Open a command prompt and type the following.

`ldapsearch -x -H ldap://localhost:10389 -D 'uid=admin,ou=system' -w secret`