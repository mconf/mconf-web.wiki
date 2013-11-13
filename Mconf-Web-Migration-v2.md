_<font color=red>Note: this is a currently draft</font>_

## Notes

This guide shows how to migrate from Mconf-Web 0.8 to Mconf-Web 2.0. **A lot** was modified in the application and in the server setup and configurations, so read the instructions carefully and be aware that it might take some time to finish all the steps necessary.

## Preparation

### Backup!

Backup everything you can before proceeding, it's the best way to prevent problems. If possible, clone your entire machine and keep it safe in case you need it. If not possible, you should backup at least your database and the application files. More about it [in this page](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-Manual#backup).

### Update your system

Make sure you update your system packages to their latest versions:

```bash
$ sudo apt-get update
$ sudo apt-get upgrade
```

### Restart your server

```bash
$ sudo shutdown -r now
```

### Stop the application

```bash
$ sudo /etc/init.d/god terminate
$ sudo service apache2 stop
```


## Migration

Execute the steps below in the order they appear in this guide.

### Replace RVM by rbenv

Mconf-Web now recommends the use of [rbenv](https://github.com/sstephenson/rbenv) instead of RVM to install ruby.

At first, remove RVM and everything related to it:

```bash
rvm implode
```

The command above might show a few warnings that some files could not be removed. If it does, **remove these files yourself**.

**Restart your terminal!**

Once RVM is properly removed, proceed to the standard installation of rbenv, ruby and bundler, as shown [in this page](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-Manual-v2#2-ruby).

<font color=red>TODO: Set specific versions for bundler **and** rubygems</font>

### Move the application to `/var/www/mconf-web/`

Previously Mconf-Web was by default installed at `~/mconf-web/current/`. Now this path changed to `/var/www/mconf-web/current/`. We still assume you are deploying using a user named `mconf`.

Notice that if you already have Mconf-Web in another folder, you don't necessarily have to move it, but you will have to recheck all configurations to make sure they point to the correct path.

Move it and make sure you user has permission to access it:

```bash
$ sudo mv ~/mconf-web /var/www/
$ sudo chown -R mconf:www-data /var/www/mconf-web
```

If you have any symbolic links inside the folder `mconf-web`, you will have to recreate them. If you're deploying using Capistrano ([this guide](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-with-Capistrano)), for instance, you will have to update several links:

```bash
$ cd /var/www/mconf-web
$ rm current
$ ln -s "/var/www/mconf-web/releases/`ls /var/www/mconf-web/releases/ | sort -n -r | head -1`" current
$ cd current
$ rm attachments log
$ ln -s /var/www/mconf-web/shared/attachments attachments
$ ln -s /var/www/mconf-web/shared/log log
$ rm assets logos system
$ ln -s /var/www/mconf-web/shared/assets assets
$ ln -s /var/www/mconf-web/shared/public/logos logos
$ ln -s /var/www/mconf-web/shared/system system
```

Make sure the folders that are used to upload content have permissions that allow it:

```bash
$ sudo chmod -R g+w /var/www/mconf-web/current/attachments
$ sudo chmod -R g+w /var/www/mconf-web/current/public/logos
$ sudo chmod -R g+w /var/www/mconf-web/current/public/uploads
```

Update the configurations of Apache. Edit the file `/etc/apache2/sites-available/mconf-web` and, if you enabled HTTPS, the file `/etc/apache2/sites-available/mconf-web-ssl`. The references to the old application path should be updated to `/var/www/mconf-web/current`

<font color=red>TODO: For whenever need to have all gems and new version of the application already installed</font>

<font color=red>TODO: For logrotate have to update the example files in the repository. Then remove the old ones and install again.</font>

<font color=red>TODO: Edit permissions on the folders that should be editable</font>

### Replace God by Monit

Remove God (**be carefull, it will remove all files associated with God!**):

```bash
# if you removed RVM you don't need this next command, all gems have already been removed
$ gem uninstall god -v 0.12.1

$ sudo rm -r /etc/god/
$ sudo update-rc.d -f god remove
$ sudo rm /etc/init.d/god
```

[[Install and configure Monit|Mconf-Web-Deployment-Install-Monit]].

### Capistrano

* Update mconf/mconf-web-caphub
* mconf-web:production setup:migrate_v2


## ToDo list

Notes on the migration to version 2:

* The format of `setup_conf.yml` changed, it has to be adjusted locally or the migration will fail.
* All logos will be moved to a new folder, but the old folder will still be there at `/public/logos/`.
* Add `public/uploads` to the repository by default.
* Attachments are still under `attachments/`, but should be at some other place, maybe `public/uploads/attachments`.
* Permissions in the shared folders
* Update passenger:
  * `gem install passenger -v '4.0.19'`
  * _TODO_: Update it in the gemfile or remove it from there
* New dependencies for BigbluebuttonRails (have to consider what has to be updated in Mconf-Web):
  * strong_parameters
  * resque and redis
    * Have to run resque workers in development and production
    * Update https://github.com/mconf/mconf-web-caphub scripts
* Remove vendor/plugins/station and download again
