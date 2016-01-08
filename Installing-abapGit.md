## ABAP Report ##
Copy the [ABAP code](https://raw.githubusercontent.com/larshp/abapGit/master/zabapgit.abap) into new report via SE38 or SE80. To update abapGit to a newer version, replace the code in the report with the most recent.

To use the online feature, SSL must be setup. Offline projects will work behind firewalls and without SSL.

## STRUST/SSL setup(online projects only) ##

##### Option a) #####
1. Goto github, find the certificate that it is using
2. Download certificate from https://www.digicert.com/digicert-root-certificates.htm

##### Option b) #####
1. Use Firefox to go to https://github.com
2. Click on the lock icon and then "More Information ..." and there "View Certificate"
3. Switch to the Details Tab and choose the first certificate of the tree and click Export
4. Do the same for the next certificate in the tree

##### Then continue here #####
1. Install the certificates in STRUST under "SSL System Client SSL Client (Anonymous)"
2. Restart ICM using transaction SMICM (NetWeaver Release 7.01 or lower)

Report [ZABAPGIT_TEST_SSL](https://github.com/larshp/abapGit/blob/master/extra/zabapgit_test_ssl.abap) can be used to verify that the connection works.

Also see blogs
* http://scn.sap.com/people/jens.gleichmann/blog/2008/10/31/calling-webservices-from-abap-via-httpsssl-with-pfx-certificates
* http://scn.sap.com/people/thomas.jung/blog/2004/11/17/bsp-a-developers-journal-part-xiv--consuming-webservices-with-abap

The certificate list should end up looking something like this:
![STRUST!](img/strust.png)

## Done ##
Run report