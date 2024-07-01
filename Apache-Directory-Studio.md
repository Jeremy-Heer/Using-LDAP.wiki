Apache Directory Studio is a terrific LDAP browser. It is actively maintained, cross platform, and has many helpful features. One such feature is an embedded LDAP server. The embedded LDAP server is useful to quickly demonstrate and test various LDAP features.

## Download and Install
* Java is required. If not already installed, choose your preferred distribution.
  * https://www.oracle.com/java/technologies/downloads/
  * https://openjdk.org/
  * https://adoptium.net/
* https://directory.apache.org/studio/
* The Windows download is an installer. Run the installer.
* For Linux, the download is zipped archive. Extract the archive.

## Launching
* If you installed on Windows, then launch from the Start menu.
* If you installed on Linux, then run ApacheDirectoryStudio from the extracted folder.
* Close the Welcome tab.

## Creating and Launching an embedded development LDAP server
1. Locate the **LDAP Servers** tab, click the new server icon
![](https://raw.githubusercontent.com/Jeremy-Heer/Using-LDAP/main/images/ApacheDir-NewServer.jpg)
1. Accept the defaults and Finish
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/ApacheDir-NewServer2.jpg)
1. Highlight the server and then select green arrow to launch.
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/ApacheDir-NewServer3.jpg)

## Create a connection and connect to an embedded LDAP instance.
1. Right click the LDAP Server instance and select **Create a Connection**
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/CreatingConnection2EmbededInstance.jpg)
1. Under the Connections tab, click the open connection icon
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/Connecting2EmbededInstance.jpg)

## Import sample data
1. Highlight the ApacheDS connection
1. File - Import - LDAP Browser - LDIF into LDAP
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/ImportLDIF1.jpg)
1. Select sampleData.ldif and Finish
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/ImportLDIF2.jpg)
1. You should now have data you can browse in the LDAP Browser tab
![](https://github.com/Jeremy-Heer/Using-LDAP/blob/main/images/ImportLDIF3.jpg)

We will be using the embedded ApacheDS from Apache Directory Studio. Make sure the embedded ApacheDS is started (LDAP Servers tab) and you have opened its connection (Connections tab).

## New Search Dialog

The new search dialog can be opened in several ways.
* Right click anywhere inside the LDAP Browser tab
* Right click on an LDAP branch - New - New Search. This prepopulates the Search Base
* File - New - LDAP Browser - LDAP Search

## Exporting to LDIF

1. Right click either an existing saved search, or right click a branch and choose Export - LDIF Export
1. Customize the search as needed to include or exclude the data your after and click Next
1. Enter the file name and location then Finish

## Batch Operations
Batch operations allow you to perform repetitive modify operations for multiple LDAP entries. The entries to modify are the result of a search. The operations to perform can be a modify, delete, or an LDIF changetype fragment.

1. Either right click an existing search, branch in the LDAP tree, or choose File - New - LDAP Batch Operation.
1. Choose either the current selection or create a new search.
1. Select the type of operation to perform.
