*This page is part of the Mconf-Web deployment guide described in [[this page|Mconf-Web-Deployment-Manual]].*

These instructions are targeted for the new version of Mconf-Web currently in the branch [`branch-v2`](https://github.com/mconf/mconf-web/tree/branch-v2).

_<font color=red>Note: this is a currently draft</font>_


## Installing and configuring logrotate for Mconf-Web

[Logrotate](http://linuxcommand.org/man_pages/logrotate8.html) is a utility that prevents logs from getting to big creating new files and compacting the old ones.

You server should already have it installed, but if it doesn't, install it with:

```bash
$ sudo apt-get install logrotate
```

The configuration file for logrotate can be copied from Mconf-Web's repository with:

```bash
$ sudo curl https://raw.github.com/mconf/mconf-web/branch-v2/config/logrotate/mconf-web -o /etc/logrotate.d/mconf-web
```

If you have Mconf-Web installed in a path other than `/var/www/mconf-web/current`, you will have to edit the  application path in the configuration file above.

Then set the permissions and activate logrotate:

```bash
$ sudo chown root:root /etc/logrotate.d/mconf-web
$ sudo chmod 644 /etc/logrotate.d/mconf-web
$ sudo logrotate -s /var/lib/logrotate/status /etc/logrotate.d/mconf-web
```

If the last command doesn't print any errors, it should be working. Check the `log` folder inside your Mconf-Web to see if the log files have been changed.