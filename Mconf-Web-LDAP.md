These instructions are targeted for the new version of Mconf-Web currently in the branch [`branch-v2`](https://github.com/mconf/mconf-web/tree/branch-v2).

_<font color=red>Note: this is a currently draft</font>_

# Server configuration

If you do not want to connect to LDAP using LDAPS (secure connection) you can skip this section and move to the "Website configuration" section.

If you choose to enable LDAPS you must follow these two steps, they are:

* Step 1 - Configure the file `/etc/ldap/ldap.conf`
  * In this file you should put the full path where you're going to place the certificate for the ldap server;
* Step 2 - Place the certificate for the LDAP server
  * Now you must place the certificate on the specified path chosen on the latter step (step 1).

For now this is all that is necessary to be done to successfully connect to a LDAP server using LDAPS (port 636) to create a secure connection to the server.

# Website configuration

To be able to use LDAP authentication you must set some variables that are going to define the correct usage of the LDAP server and its data. To set these variables you have to go to the management page ([read more about it here](Mconf-Web-Configuring-the-Website)). The variables are:

* `LDAP: Enable authentication`: Check it to enable authentication via LDAP.
* `LDAP: Server IP or domain`: Insert the IP or domain of the LDAP server (e.g. '192.111.22.33' or 'ldapserver.any.com').
* `LDAP: Server port`: Insert the port which will be used to connect to the LDAP server (for LDAPS connection use 636).
* `LDAP: Full DN for the user`: Insert the full DN (Distinguished Name) of the user to be used to connect to the LDAP server.
* `LDAP: User password`: Insert the password for the user that is going to access the LDAP server.
* `LDAP: Full DN for UsersTreebase`: This specifies the LDAP branch (DN) where the users that need to authenticate are located.
* `LDAP: Field to obtain the username`: Specifies which attribute returned by LDAP will be used to obtain the username of a user (e.g.: 'uid').
* `LDAP: Field to obtain the user's email`: Specifies which attribute returned by LDAP will be used to obtain the email of a user (e.g.: 'mail').
* `LDAP: Field to obtain the user's full name`: Specifies which attribute returned by LDAP will be used to obtain the full name of a user (e.g.: 'cn').

Once all options are set, the users will have an option to log in via LDAP, as seen in the image below:

![Checkbox option to login via LDAP](https://github.com/mconf/mconf-web/wiki/images/login-ldap-option.png "Checkbox option to login via LDAP")

The user will only be authenticated via LDAP if this checkbox is checked! Otherwise the application *will not* try to authenticate via LDAP.

If you have problems, check your log for messages starting with `LDAP:`. They are added by the authentication class, that can be found [here](https://github.com/mconf/mconf-web/blob/master/lib/devise/strategies/ldap_authenticatable.rb).
