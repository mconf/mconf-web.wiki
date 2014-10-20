_<font color=red>Note: this is a currently draft</font>_

## Notes

This guide shows how to migrate from Mconf-Web 0.8.1 to Mconf-Web 2.0. **A lot** was modified in the application and in the server setup and configurations, so read the instructions carefully and be aware that it might take some time to finish all the steps necessary.

If you run into any issue during the migration, first take a look at the "migration notes" at the end of this page, you might find the help you need there.

## Preparation

### Backup!

Backup everything you can before proceeding, it's the best way to prevent problems. If possible, clone your entire machine and keep it safe in case you need it. If not possible, you should backup at least your database and the application files. More about it [in this page](https://github.com/mconf/mconf-web/wiki/Deployment-Manual#backup).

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

### Install new packages

Install all packages needed by the new version of Mconf-Web following the section "[[1. System Packages|Deployment-Manual#1-system-packages]]" of the installation manual.

### Replace RVM by rbenv

Mconf-Web now recommends the use of [rbenv](https://github.com/sstephenson/rbenv) instead of RVM to install and use ruby.

At first, remove RVM and everything related to it:

```bash
rvm implode
```

The command above might show a few warnings that some files could not be removed. If it does, **remove these files yourself**.

If you need more help to remove RVM, there is plenty of information in the Internet. Here are some examples of pages that can help you:

* https://coderwall.com/p/kzlweq
* http://stackoverflow.com/questions/3558656/how-can-i-remove-rvm-ruby-version-manager-from-my-system
* http://stackoverflow.com/questions/3950260/howto-uninstall-rvm

After removing RVM, **restart your terminal!**

Once RVM is properly removed, proceed to the standard installation of rbenv, ruby and bundler, as shown in the section "[2. Ruby](https://github.com/mconf/mconf-web/wiki/Deployment-Manual#2-ruby)" of the installation manual.

### Update the code to the new version

**Warning:** The commands below will remove any local changes you might have done in your application files. If you did change anything, backup your changes first!

```bash
$ cd /var/www/mconf-web/current
$ git fetch --all
$ git reset --hard origin/master
```

### Move the application to `/var/www/mconf-web/`

Previously Mconf-Web was by default installed at `~/mconf-web/current/`. Now this path changed to `/var/www/mconf-web/current/`. We still assume you are deploying using a user named `mconf`.

Notice that if you already have Mconf-Web in another folder, you don't necessarily have to move it, but you will have to recheck all configurations to make sure they point to the correct path.

Move it and make sure you user has permission to access it:

```bash
$ sudo mv ~/mconf-web /var/www/
$ sudo chown -R mconf:www-data /var/www/mconf-web
```

If you have any symbolic links inside the folder `mconf-web`, you will have to recreate them. If you're deploying using Capistrano ([this guide](https://github.com/mconf/mconf-web/wiki/Deployment-with-Capistrano)), for instance, you will have to update several links:

```bash
$ cd /var/www/mconf-web
$ rm current
$ ln -s "/var/www/mconf-web/releases/`ls /var/www/mconf-web/releases/ | sort -n -r | head -1`" current

$ cd current
$ rm attachments log
$ ln -s /var/www/mconf-web/shared/log log
$ ln -s /var/www/mconf-web/shared/attachments attachments

$ cd public
$ rm assets logos system uploads
$ ln -s /var/www/mconf-web/shared/assets assets
$ ln -s /var/www/mconf-web/shared/system system
$ ln -s /var/www/mconf-web/shared/public/logos logos
$ ln -s /var/www/mconf-web/shared/public/uploads uploads
```

Make sure the folders that are used to upload content have permissions that allow it:

```bash
$ sudo chmod -R g+w /var/www/mconf-web/current/attachments
$ sudo chmod -R g+w /var/www/mconf-web/current/public/logos
$ sudo chmod -R g+w /var/www/mconf-web/current/public/uploads
```

There are still several configurations that have to be updated to point to this new application path. This will be done in the following sections.

### Update all dependencies

First remove a git submodule that is now installed as a gem:

```bash
$ cd /var/www/mconf-web/current
$ rm -fr .git/modules/vendor/
$ rm -fr vendor/plugins/station/
```

Remove the following lines from the file `.git/config`:

```
[submodule "vendor/plugins/station"]
    url = git://github.com/mconf/station.git
```

Then update the gems. First open at the following file to check if it has an entry pointing to the old application path:

```bash
.bundle/config
```

If it does, change it to the new path `/var/www/mconf-web/current`.

Then install the gems:

```bash
$ bundle install --without=development test
```

### Update your configuration files

The format of the `config/setup_conf.yml` file has changed. Open your file and the [new example file](https://github.com/mconf/mconf-web/blob/master/config/setup_conf.yml.example) and compare them. Change the structure of your file to be like the new example file.

You can find more information about it [[in this page|Configuration-Files#configuring-the-application-setup_confyml]].


### Update the database

This is a very important and delicate step in the migration. We recommend [[you backup your database first|Deployment-Manual#backup]], so if anything goes wrong you can recover it, solve the errors and try to migrate again.

We will also store the output of this migration into `db-migration.txt`, so you can look at it later on if needed. The command will also output what is happening in your console, so keep an eye open to possible errors in the migration.

```bash
$ RAILS_ENV=production bundle exec rake db:migrate | tee db-migration.txt
```

This migration was tested with different databases with a lot of data in them. But it is always possible that your database will have something unexpected that can break the migration or generate inconsistent data. So keep the `db-migration.txt` for as long as you can, so you can look at it later if needed.

### Compile the assets

This will compile all assets (javascripts and stylesheets) that are used by the clients. It usually takes a few minutes to complete.

```bash
RAILS_ENV=production bundle exec rake assets:precompile
```

### Update Passenger and Apache's configurations

First remove the old version of Passenger:

```bash
# if you removed RVM you don't need this next command, all gems have already been removed
$ gem uninstall passenger
```

Then install Passenger and its module for Apache again, following [[this section of the installation guide|Deployment-Install-Passenger#passenger-with-apache]].

With the new version of Passenger installed, you just have to check Apache's configuration files.

Edit the file `/etc/apache2/sites-available/mconf-web` and, if you enabled HTTPS, the file `/etc/apache2/sites-available/mconf-web-ssl`. The references to the old application path should be updated to `/var/www/mconf-web/current`.

Also verify if your configuration files are similar to the examples we have for Mconf-Web:

* If using Mconf-Web on port 80, without SSL: [this file](https://github.com/mconf/mconf-web/blob/master/config/webserver/apache2.example)
* If using Mconf-Web on port 443, with SSL: [this file for port 80](https://github.com/mconf/mconf-web/blob/master/config/webserver/apache2_ssl_80.example), [this file for port 443](https://github.com/mconf/mconf-web/blob/master/config/webserver/apache2_ssl_443.example)
* If using Mconf-Web with Shibboleth: [this file](https://github.com/mconf/mconf-web/blob/master/config/webserver/apache2_shibboleth.example)

### Update Logrotate

Remove the old configuration file:

```bash
$ sudo rm /etc/logrotate.d/mconf-web
```

Install it again [[following the updated guide|Deployment-Install-Logrotate]].

### Update Whenever (crontab)

Whenever will update your crontab. First look at your current crontab with:

```bash
$ crontab -l
```

Then update it:

```bash
$ cd /var/www/mconf-web/current
$ RAILS_ENV=production bundle exec whenever --update-crontab
```

Check the results. You might have duplicated entries for Mconf-Web, some for the old version and some for the new version. If it happens, you can simply edit your crontab to remove the old enties.

```bash
$ crontab -l

# to edit the crontab, if necessary:
$ crontab -e
```

### Replace God by Monit

Remove God (**be carefull, it will remove all files associated with God!**):

```bash
# if you removed RVM you don't need this next command, all gems have already been removed
$ gem uninstall god

$ sudo rm -r /etc/god/
$ sudo update-rc.d -f god remove
$ sudo rm /etc/init.d/god
```

[[Install and configure Monit|Deployment-Install-Monit]].


### Update the recordings

The structures in which recordings are stored in the database changed, so we need to fetch recordings again from the web conference servers to update the database. This will happen periodically (check your crontab), but you can do it now to prevent problems.

```bash
$ cd /var/www/mconf-web/current
$ RAILS_ENV=production bundle exec rake bigbluebutton_rails:recordings:update
```

## Final cleanup

When you migrated the database, logos, avatars and attachments were moved to new directories, but the old ones were left where they were. You can now remove them or move them somewhere else:

```bash
$ rm -r /var/www/mconf-web/current/attachments
$ rm -r /var/www/mconf-web/current/public/logos
```

## Restart and test it

Either restart your server or restart the application using [[this guide|Deployment-Manual#restart]] and test it!


## Migration notes

More information that might help you with the migration:

* All logos will be moved to a new folder: `public/uploads/`, but the old folder will still be there at `/public/logos/`.
* Attachments were moved from `attachments/` to `/private/uploads/attachments/`. There's a migration to migrate from the old files to the new ones that will make the database consistent, but will not remove obsolete attachments from the disk. The migration has a lot of output messages to indicate attachments that are being removed. Search for the string "attachment being removed from the database (but not from the disk!)" when migrating the database if you want to know the files that can be removed.
* To find possible errors when migrating the logos, search for the string: `error saving the target:`. You shouldn't worry about the warnings `WARN: Migration found a logo without a proper owner, logo will be lost` they are normal (the same logos were stored in several files, one for each resolution; most of them are ignored in the migration, generating this warning).
* The database migration might take some long minutes to finish, depending on how big is your database. The slowest steps are usually these: `GenerateNewLogos`, `RemoveMetadataFromRooms`, `MigrateEventsToMwebEvents`, `CreateRecentActivities`, and `GenerateNewAttachments`.

# ToDo

* Add `public/uploads` to the repository by default.
* Update https://github.com/mconf/mconf-web-caphub scripts for resque/redis
* Update all old wiki pages to use "-v1" at the end. Recheck all links. Add a header notice saying they are instructions for versions `0.x`.
* Update all new wiki pages to be the default pages. Remove header notices, wip warnings. Recheck all links to remove "-v2". Review all links that point to "branch-v2" to point to (latest?, master?)
