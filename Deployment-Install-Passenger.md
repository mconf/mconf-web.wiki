&rarr; _For the development version of Mconf-Web from the branch `master`._

## Passenger with Apache 2.4

Install Passenger (it's a ruby gem) and its module for Apache. Passenger has a nice installer that will compile the Apache module and install it for you. If some dependency is missing it will warn you and help you install it. Run the following commands:

```bash
$ gem install passenger -v 4.0.59
$ rbenv rehash
$ passenger-install-apache2-module
```
The application `passenger-install-apache2-module` is interactive and has the following steps:

1. Check for dependencies: If your system is missing any required software, it will warn you and tell you how to install them. You have to install **all packages suggested!** Simply exit the passenger installer, install the packages and then run the passenger installer again;
2. Automatically compile and install the module for Apache;
3. It will show you some lines that must be added the you Apache configuration file. Ignore this for now, the next step of this guide will show you how to configure it.
4. In the last step it will give you an example of how to deploy an application. Ignore the example for now, the next step of this guide will show you the specific configurations for Mconf-web.

Once Passenger has finished installing, enable its module in Apache with:

```bash
$ passenger-install-apache2-module --snippet | sudo tee /etc/apache2/conf-available/mconf-passenger.conf
$ sudo a2enconf mconf-passenger
```

This will create a new configuration file with the Passenger module snippet, the same block Passenger showed you in the last item after the installation.

See more about Passenger at [their website](https://www.phusionpassenger.com/) and [read this guide](http://www.modrails.com/documentation/Users%20guide%20Apache.html) to see more about how it can be used with Apache.

### Apache configurations

By default Apache is installed at `/etc/apache2/` and it's configuration file will be at `/etc/apache2/apache2.conf`.
You can add configuration files at `/etc/apache2/conf-available/` and sites at `/etc/apache2/sites-available/`.

At first we enable some modules in Apache and remove any default site (in case it exists):

```bash
$ sudo a2enmod rewrite
$ sudo a2enmod xsendfile
$ sudo rm /etc/apache2/sites-enabled/*  # be careful if you have something installed already!
```

Now you need to add a configuration file for Mconf-Web. You might just download our example and edit it:

```bash
$ sudo wget https://raw.github.com/mconf/mconf-web/master/config/webserver/apache2.example -O /etc/apache2/sites-available/mconf-web.conf
```

The file will be saved at `/etc/apache2/sites-available/mconf-web.conf`.

You should change `YOUR_HOST` by your IP or domain and `/YOUR_MCONF_WEB/public` (both occurrences) to the path to your Mconf-Web application, that should be `/var/www/mconf-web/current/public` (don't forget to point to the **public** directory!).

Review also the `LimitRequestBody` option, that is used to limit the size of files uploaded to Mconf-Web and defaults to 15 MB. You can change it to whatever you want, just remember to also change the option available in the [[management configuration of your site|Configuring the Website]] to the same value you configure on Apache. Notice that Apache uses 2014 as the multiplier for file sizes. This means that, if you set "15 MB" as the maximum file size in Mconf-Web, for example, you need to set "15728640" in Apache. These are some other examples of matching values in Mconf-Web and in Apache:
* 5 MB = 5242880
* 10 MB = 10485760
* 50 MB = 52428800


After editing the file, enable it in Apache with:

```bash
$ sudo a2ensite mconf-web
```

At last, restart Apache and it should be ready to serve Mconf-Web:

```bash
$ sudo service apache2 restart
```
