_<font color=red>Note: this is a currently draft</font>_

This instructions are targeted for the new version of Mconf-Web currently in the branch [`branch-v2`](https://github.com/mconf/mconf-web/tree/branch-v2).
It uses **Rails 3.2** and **Ruby 1.9.3-p194**.

## Setting up the development environment

### Manual setup

* First, you need to install some system packages used by Mconf-web:

    ```bash
$ sudo apt-get install wget make curl git-core libruby aspell-es aspell-en libxml2-dev \
                       libxslt1-dev libmagickcore-dev libmagickwand-dev imagemagick \
                       libmysqlclient-dev mysql-server zlib1g-dev build-essential \
                       libreadline-dev libsqlite3-dev libssl-dev
    ```

* Then install Ruby. We recommend the use of [rbenv](https://github.com/sstephenson/rbenv). See [their README file](https://github.com/sstephenson/rbenv/blob/master/README.md) for instructions on how to install it. Install also the [ruby-build plugin](https://github.com/sstephenson/ruby-build). Once rbenv and ruby-build are installed, install the target ruby, ruby 1.9.3-p194. At last, install `bundler` using `gem bundle install`.

    See below the commands you can run to do all those things. But first please look at the instructions pointed above and learn what those tools are used for.

    ```bash
# If you have RVM installed, remove it first!

# Install rbenv
$ git clone git://github.com/sstephenson/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc

# install ruby build
$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build

# install ruby
$ rbenv install 1.9.3-p194
$ rbenv rehash

# check that you have the correct version of ruby set
$ rbenv version
> 1.9.3-p194 (set by ~/mconf-web/.ruby-version)

# install bundler
gem install bundler
    ```

* Clone mconf-web:

    ```bash
$ git clone git://github.com/mconf/mconf-web.git
    ```

* Install gems and git submodules with:

    ```bash
$ git submodule init
$ git submodule update
$ bundle install
    ```

* Set up your system (it creates some configuration files and updates git submodules):

    ```bash
$ bundle exec rake setup:basic
    ```

* Configuration files. The command above created some files that you need to configure to be able to run the application. They are already formatted with a standard structure, but some information is sensible and unique for each setup, so *you really need* to edit them. The files are:
  * `config/database.yml`: configures the database. See [[this page|Mconf-Web-Configuration-Files#configuring-the-database-databaseyml]] for more details about this file.
  * `config/setup_conf.yml` contains the basic configuration data that will be used during the database setup and when the application is initialized. See [[this page|Mconf-Web-Configuration-Files#configuring-the-application-setup_confyml]] for more details about this file.
  * `config/deploy/conf.yml` configurations for deployment with Capistrano.

* Setup the database. It will drop and recreate your _development_ database, create basic data (<b>you need</b> this data to run the application) and populate the db with test data.

    ```bash
$ bundle exec rake setup:db
    ```

* Run the command below to start the server and open your browser and go to `localhost:3000`.

    ```bash
$ bundle exec rails server
    ```

## Fake test data

You can create fake data in your development database using the following rake task:

```bash
$ bundle exec rake setup:populate
```

It will create users, spaces, posts and everything you need to have a populated web site and test your modifications.

## Testing

Proceed to [[this page|Mconf-Web-Testing]].

## Development Tips

Proceed to [[this page|Mconf-Web-Development-Tips]].

## Configuring the website

Mconf-Web stores all its configurations in a database and provides a **management interface** in the website where the admin user can edit most of these configurations. See [[this page|Mconf-Web-Configuring-the-Website]] for more details.

Also, the configurations that can be edited in the management interface can also be configured using the file `config/setup_conf.yml`. See [[this page|Mconf-Web-Configuration-Files]] for more details on how it works.