&rarr; _For the development version of Mconf-Web from the branch `master`._

&rarr; _**Important**: You will be deploying a development version, that is constantly changing. This guide will be updated frequently and might be outdated. Do it at your own risk._

# Overview

This is a step-by-step guide showing every detail needed to install Mconf-Web. If you have experience deploying a Rails application this guide should look very familiar to you.

Mconf-Web is developed in and targeted to Ubuntu systems. We recommend the use of an specific version of Ubuntu (see below).

The recommended setup for the latest version of Mconf-Web is:

1. [Ubuntu](http://www.ubuntu.com/) 12.04 operating system with a user named `mconf`.
2. Ruby is installed with [rbenv](https://github.com/sstephenson/rbenv).
3. [Phusion Passenger](http://www.modrails.com/) (ruby app server).
4. [Apache](http://httpd.apache.org/) web server.
5. [MySQL](http://www.mysql.com/) database.

This guide guide will instruct you on how to set up this environment.

Mconf-Web can also be adapted to your needs. It is a Ruby on Rails application, so the deployment process is very similar to the deployment of any other Rails application. It should work on any operating system that has Ruby available (and most of them do). But be aware that changing any of these components will probably require modifications in the configuration files and scripts (and maybe even some code changes). Some things, such as trying out a new version of Ubuntu, shouldn't be troublesome. Be careful if you're doing it, the instructions here were not tested in other environments than the one described above.

# Installing Mconf-Web

## System Packages

You need to install some system packages before you can run Mconf-web in production:

```bash
$ sudo apt-get update
$ sudo apt-get install curl make git-core libruby aspell-es aspell-en \
    libxml2-dev libxslt1-dev libmagickcore-dev libmagickwand-dev imagemagick \
    libmysqlclient-dev zlib1g-dev build-essential libreadline-dev \
    nfs-common libcurl4-openssl-dev mysql-server redis-server openjdk-7-jre
```

This will install several libraries and a few applications and tools needed by Mconf-Web.

You will be prompted to type a password for MySQL's root user in case you don't have MySQL server installed yet.


## Ruby

Mconf-web uses Ruby **2.1.2**. To install Ruby, we suggest the use of [rbenv](https://github.com/sstephenson/rbenv).

But you have other options:

* Using RVM: see [this page](https://rvm.io/rvm/install/).
* Using apt packages.
* From source.

From now on, we will assume you will use rbenv, so if you decide for another method you might have to adapt some of commands in the rest of this guide.

The commands below will show you how to install rbenv. In short, this is what you will be doing:

* Install rbenv
* Install the plugin [ruby-build plugin](https://github.com/sstephenson/ruby-build), that will actually be used to install ruby
* Install the target ruby
* Install bundler

**Important: if you have RVM installed, you should remove it first!**

```bash
# Install rbenv
$ git clone git://github.com/sstephenson/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ source ~/.bashrc

# install ruby build
$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

# install ruby
$ rbenv install 2.1.2
$ rbenv rehash

# set this version of ruby as the default and check it is correct
$ rbenv global 2.1.2
$ rbenv version
> 2.1.2 (set by /home/mconf/.rbenv/version)

# install bundler
$ gem install bundler -v '1.7.2'
$ rbenv rehash
```

_**TODO**: maybe there are dependencies (apt packages) we have to install before ruby_

## Download the application

We'll assume the application is going to be installed at `/var/www/mconf-web/current`. You can change this, but be aware that you might have to adapt several configuration files during the rest of the installation. We'll also assume your user is named `mconf`.

Install git if you don't have it and clone Mconf-Web:

```bash
$ sudo mkdir -p /var/www/mconf-web/current
$ sudo chown mconf:www-data /var/www/mconf-web/current # www-data is for Apache
$ git clone git://github.com/mconf/mconf-web.git /var/www/mconf-web/current
```

Next, change your repository to the version you want to deploy:

```bash
$ cd /var/www/mconf-web/current
$ git checkout master
```

The versions available are the tags available. To see all versions, go to [this page](https://github.com/mconf/mconf-web/tags). You can also deploy the branch "latest", it will always point to the latest version available.

With the repository you can now install the dependencies. Run the commands below:

```bash
$ bundle install --path vendor/bundle --without=development test
```

_**TODO**: bundle the entire application and dependencies in a single file and make it available in the [releases page](https://github.com/mconf/mconf-web/releases)?_

## Edit the configuration files

There are two files that need to be configured. At first, copy the example files:

```bash
$ cp /var/www/mconf-web/current/config/setup_conf.yml.example /var/www/mconf-web/current/config/setup_conf.yml
$ cp /var/www/mconf-web/current/config/database.yml.example /var/www/mconf-web/current/config/database.yml
```

See below what you have to edit in `setup_conf.yml` and `database.yml`:

* `database.yml` configures the database and **it must be configured now**. By default, MySQL will be used. You only need to set the variables `username` and `password` (for all environments) with the user that will be used to access MySQL and his password. We recommend a user other than `root` (usually `mconf`). See in the section 4.1. below how to create this user.

* `setup_conf.yml` has general configurations for the web application and **it's optional right now**: if you don't edit it now you can later use Mconf-Web's management interface (see [[this page|Configuring-the-Website]]). Note: if you don't edit this file, by default the administrator account will use the email `admin@default.com`, login `admin` and password `admin`.

To learn more about the other options in these files, see [[this page|Configuration-Files]].


### Database and user

This section explains how to create a database for Mconf-Web with a user named `mconf` and give him access to it.

First open MySQL's console (you will have to enter the password for the `root` user):

```bash
$ mysql -u root -p
```

(If you're having trouble with the root password in MySQL, see [this FAQ entry](https://github.com/mconf/wiki/wiki/FAQ#wrong-username-andor-password-for-mysql).)

To create the database run:

```sql
CREATE DATABASE mconf_production;
```

Then create the user (**change all occurrences of `password` below by the actual password**):

```sql
CREATE USER "mconf"@"localhost" IDENTIFIED BY "password";
GRANT ALL PRIVILEGES ON mconf_production.* TO "mconf"@"localhost" IDENTIFIED BY "password";
FLUSH PRIVILEGES;
```


## Application configurations

With the configuration files properly set, we'll now set up the database and generate a new [secret key](http://www.railsrocket.com/rake-secret) for the application:

```bash
$ cd /var/www/mconf-web/current
$ RAILS_ENV=production bundle exec rake db:drop db:create db:reset

# This command will not output anything, but it will change the secret token in the file secret_token.rb.
# Run the command as many times as you want and check the file to see the token change.
$ sed -i "s/secret_token =.*/secret_token = '`RAILS_ENV=production bundle exec rake secret`'/g" ./config/initializers/secret_token.rb
```

Then precompile the assets (this might take a few minutes to finish):

```bash
$ bundle exec rake RAILS_ENV=production RAILS_GROUPS=assets assets:precompile
```

## Web server

The web server we use to host Mconf-Web is Apache. We also use [Passenger](http://www.modrails.com/) to server the application together with Apache. So you'll have to install Passenger and use it in the configurations of Apache. See the guide below how to do it:

* [[Guide to install Passenger|Deployment-Install-Passenger]]

At this point you should already be able to access your application in your browser!

## System-wide configurations

This contains the extra configurations you need to do on your server to properly run Mconf-Web.

* Monit: a process monitoring tool, see: [[Guide to install Monit|Deployment-Install-Monit]]
* Whenever: a gem used to set up the crontab with tasks for Mconf-Web, see: [[Guide to use Whenever|Deployment-Guide-Whenever]]
* Logrotate: a tool to reduce the size of logfiles, see: [[Guide to use Logrotate|Deployment-Install-Logrotate]]

At this point you finished installing Mconf-Web. The first thing you might want to do is [[access the application and configure it|Configuring-the-Website]].


# Maintenance tasks

## Restart

To restart the application you need to restart the web server and all processes being monitored:

```bash
$ sudo service apache2 restart
$ sudo /etc/init.d/monit stop
$ sudo monit restart all
$ sudo /etc/init.d/monit start
```

(Note: The reason we stop Monit's daemon before stopping the services is because, when using the default configuration files set by Ubuntu for Monit, if the daemon is running the command to stop the services would fail. This won't happen [if your Monit is configured to have HTTP support](http://mmonit.com/monit/documentation/monit.html#monit_httpd).)

The web server you'll need to restart every time you change anything in the application (source code) or configuration files. You don't always need to restart Monit, only if you changed anything in its configuration files or in files that the monitored processes use (for example, if you change the Gmail account settings used to send emails). If you're not sure, restart it.


## Backup

The most important backup you need is your database. If you're using MySQL, you can use the following commands to backup (and restore) the database used by Mconf-Web:

```bash
# backup: dump the database to a .sql file
$ mysqldump -u root -p mconf_production > mconf_production-`date +%F`.sql

# restore: load the .sql file
$ mysql -u root -p mconf_production < mconf_production-2011-06-21.sql
```

There are also files that are not stored in the database, such as user avatars and attachments. And you also might want to backup your log files. So make sure you back up the files in the following folders:

```bash
/var/www/mconf-web/current/private/attachments/
/var/www/mconf-web/current/public/uploads/
/var/www/mconf-web/current/log/
```


### Update

At first, update your repository and get the version you want:

```bash
$ cd /var/www/mconf-web/current
$ git pull
$ git checkout master
```

Update the dependencies:

```bash
$ bundle install --without=development test
```

Migrate the database:

```bash
$ RAILS_ENV=production bundle exec rake db:migrate
```

Recompile the assets:

```bash
$ bundle exec rake RAILS_ENV=production RAILS_GROUPS=assets assets:precompile
```

Update the crontab:

```bash
$ RAILS_ENV=production bundle exec whenever --update-crontab
```

There are also other files that might need to be updated, such as the configuration files for Monit, that will not be configured with the commands above. To check if you need to do any extra work, look at the update notes in the [[changelog page|Mconf-Web-RoadMap]].

Restart the web server as described previously.