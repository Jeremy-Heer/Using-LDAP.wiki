Capturing LDAP data to LDIF is mostly the same process as performing searches. Both ldapsearch and Apache Directory Studio both support sending search results to LDIF files.

# Using Apache Directory Studio

1. Right click either an existing saved search, or right click a branch and choose Export - LDIF Export
1. Customize the search as needed to include or exclude the data your after and click Next
1. Enter the file name and location then Finish


# Using ldapsearch

1. Construct your ldapsearch as described ..link
1. Redirect the output to a file. (ldapsearch ... > myfile.ldif)