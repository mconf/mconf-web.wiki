These instructions are targeted for the new version of Mconf-Web currently in the branch [`branch-v2`](https://github.com/mconf/mconf-web/tree/branch-v2).

_<font color=red>Note: this is a currently draft</font>_

To successfully enable LDAP authentication on the Mconf Web, you must follow these two main tutorials, the Server configuration and Website configuration:

* Server configuration

If you do not want to connect to LDAP using LDAPS (secure connection) you can skip this "Server configuration" tutorial and move to the "Website configuration" tutorial.

If you choose to enable LDAPS you must follow these two steps, they are:

Step 1 - Configure the file /etc/ldap/ldap.conf

  In this file you should put the full path where you're going to place the certificate for the ldap server;

Step 2 - Place the certificate for the LDAP server

  Now you must place the certificate on the specified path chosen on the latter step (step 1).

For now this is all that is necessary to be done to successfully connect to a LDAP server using LDAPS (port 636) to create a secure connection to the server.

* Website configuration

To be able to use LDAP authentication you must set some variables that are going to define the correct usage of the LDAP server and its data. To set these variables you must first log in as an administrator, and then go to the page "Manage" at the top of the screen. From there you choose the tab "Site" and click on the button "Edit" at the right bottom corner to edit the variables. The variables are:

Enable LDAP authentication (checkbox)

IP/NAME from LDAP server (textbox)

PORT from LDAP server (textbox)

Full DN for LDAP user (textbox)

...



