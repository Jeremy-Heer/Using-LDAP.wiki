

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
This is a list of attributes to return for each of the matching objects. When specifying the return attributes, your options include:
* List each attribute to return separated by a comma
* `*` to return all user attributes
* `+` to return all operational attributes
* `1.1` to return no attributes
* `@` followed by an objectClass to include all attributes part of this objectClass. Example: `@inetOrgPerson`.

# Other search modifiers
* Time limit
* Size Limit
* alias dereferencing
* types only

# Search Result Behavior

## Paged
Retrieves search results in smaller result pages. The client decides when to retrieve the next page. The LDAP server provides a cookie to the client which is passed back to the server when the next page is requested. This technique is useful for processing large search results. The client can process smaller pages as opposed to the entire results. This lowers the memory footprint of the client application.

## Server Side Sort
Instructs the LDAP server to sort the results before returning it to the client. 