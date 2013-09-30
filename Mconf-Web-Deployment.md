Mconf-Web is developed in and targeted to Ubuntu systems. We recommend the use of an specific version of Ubuntu (see below), but it has been tested in newer versions and should work as well (however some instructions might have to be adapted).

The recommended setup for the latest version of Mconf-Web is:

1. [Ubuntu](http://www.ubuntu.com/) 12.04 operating system with a user named `mconf`.
2. Ruby is installed with [RVM](https://rvm.beginrescueend.com/).
3. [Phusion Passenger](http://www.modrails.com/) (ruby app server).
4. [Apache](http://httpd.apache.org/) (but you can also use [Nginx](http://nginx.net/)).
5. [MySQL](http://www.mysql.com/) database.
6. Optionally, [Capistrano](https://github.com/capistrano/capistrano). Recommended only if you are a developer.

The following guides will instruct you on how to setup this environment.

Mconf-Web can also be adapted to your needs. It is a Ruby on Rails application, so the deployment process is very similar to the deployment of any other Rails application. It should work on any operating system that has Ruby available (and most of them do). But be aware that changing any of these componentes will probably require modifications in the configuration files and scripts (and maybe even some code changes).

Also make sure you read the [general recommendations](Mconf-Web-Deployment#general-recommendations) section below.

## Deployment guides

Basically all you need to start is a machine with Ubuntu and a user (suggested name: `mconf`).

* **[[Manual installation|Mconf-Web-Deployment-Manual]]**: This is a detailed guide showing how to install Mconf-Web. It allows a more flexible installation and can also help you find errors in your setup. **If you a setting up a real production server (not a test), follow this guide, so you will know what you're doing in your server**.

* **[[Using Capistrano|Mconf-Web-Deployment-With-Capistrano]]**: Capistrano is very useful for developers that want to deploy the application and be able to easily update it. It requires a development environment and at least some basic knowledge of Ruby and Rails. This is how we maintain https://mconf.org.

## General recommendations

* Always use the prefix `RAILS_ENV=production bundle exec` when running ruby/rails commands on your server. It will make sure the commands will run in the right environment (`production`) and with the correct dependecies. For example:

    ```bash
$ RAILS_ENV=production bundle exec rails console
$ RAILS_ENV=production bundle exec rake db:migrate
    ```