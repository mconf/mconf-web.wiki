<font color=red>Note: Mconf-Web with Nginx is not being tested/maintained anymore. This page is here to help whoever needs to use Mconf-Web with Nginx, but the instructions might be outdated.</font>

_This page is part of the Mconf-Web deployment described in [[this page|Deployment-Manual]]._

## Passenger with Nginx

_**Note:** If you're installing Mconf-Web in the same machine where you already have BigBlueButton, you should use Apache for Mconf-Web. If you decide to use Nginx, you'll have to configure it manually (see more about this issue [[in this page|Deploy-With-BBB]])._

To use Nginx with Passenger, first install Passenger (it's a ruby gem) and then it will help you download, compile and install Nginx. Run the following commands:

```bash
cd ~/mconf-web/current
gem install passenger -v 3.0.11   # this version is also defined in the Gemfile
passenger-install-nginx-module
```

The application `passenger-install-nginx-module` is a installer that guides you through the installation of Nginx for Passenger. It is interactive and has the following steps:

1. Check for dependencies: If your system is missing any required software, it will warn you and tell you how to install them;
2. Automatically download and install Nginx: Select the option **"1. Yes"**;
3. Where do you want to install Nginx to: You can choose the default location (just press enter). Nginx will be compiled and installed;
4. It will edit Nginx configuration file for you and give you an example of how to deploy an application. Ignore the example for now, the next step of this guide will show you the specific configurations for Mconf-web.

See more about Passenger at [their website](http://www.modrails.com/) and [check this video](http://www.modrails.com/videos/passenger_nginx.mov) to see how it can be installed along with Nginx.


### Nginx configurations

If you installed Nginx in the default location, it's configuration file will be at `/opt/nginx/conf/nginx.conf`.

Open this file and add the following content inside the `http` block, above the other `server` block. 

```
server {
    listen 80;
    server_name IP_OR_DOMAIN;
    root /home/mconf/mconf-web/current/public;
    passenger_enabled on;
    if (-f $document_root/system/maintenance.html) {
        rewrite ^(.*)$ /system/maintenance.html break;
    }
}
```

<font color="red">**Important:**</font> Don't forget to change **`IP_OR_DOMAIN`** by the IP or domain name of your server.

You can find an example of the nginx.conf we use at our repository [here](https://github.com/mconf/mconf-web/blob/latest/config/webserver/nginx.conf.example).

Since Passenger installs Nginx from source code, you won't have the script to start/stop Nginx. So we copied the script generated when you install the Nginx package in Ubuntu and made it available [here](https://github.com/mconf/mconf-web/blob/latest/config/webserver/nginx.init.example). Download it to your server with:

```bash
sudo curl https://github.com/mconf/mconf-web/blob/latest/config/webserver/nginx.init.example -o /etc/init.d/nginx
```

Now you can start/stop/restart Nginx with:

```bash
sudo /etc/init.d/nginx start
sudo /etc/init.d/nginx stop
sudo /etc/init.d/nginx restart
```

Open your browser and try to access your localhost. You might see a page with the error "404 Not Found", but that is ok in case the application not deployed yet. 