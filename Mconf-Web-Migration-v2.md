_<font color=red>Note: this is a currently draft</font>_

Notes on the migration to version 2:

* The format of `setup_conf.yml` changed, it has to be adjusted locally or the migration will fail.
* All logos will be moved to a new folder, but the old folder will still be there at `/public/logos/`.
* Move the application from `~/mconf-web/` to `/var/www/mconf-web/`. See more below.
* New version of ruby: `1.9.3-p194`
* Rbenv to replace RVM
  * Set specific versions for bundler **and** rubygems
* Remove old gems?
* Create `public/uploads`
* Permissions in the shared folders
* Update passenger:
  * `gem install passenger -v '4.0.19'`
  * _TODO_: Update it in the gemfile or remove it from there
* New dependencies for BigbluebuttonRails (have to consider what has to be updated in Mconf-Web):
  * strong_parameters
  * resque and redis
    * Have to run resque workers in development and production
    * Update https://github.com/mconf/mconf-web-caphub scripts

### Replace RVM with rbenv

`rvm implode` -- remove anything that could not be removed, RVM might show warnings

Restart your terminal

Install rbenv, ruby and bundler (see Mconf-Web-Development-v2)

### Move to `/var/www/mconf-web/`

* Move
* Update any symbolic links inside the application
  * _TODO_: list them
* Apache:
  * `/etc/apache2/sites-available/mconf-web`
  * `/etc/apache2/sites-available/mconf-web-ssl`
* Whenever?
* Logrotate?


### Replace God by Monit

Remove God (**be carefull, it will remove all files associated with God!**):

```bash
$ gem uninstall god -v 0.12.1
$ sudo rm -r /etc/god/
$ sudo update-rc.d -f god remove
$ sudo rm /etc/init.d/god
```

[[Install and configure Monit|Mconf-Web-Deployment-Install-Monit]].

### Capistrano

* Update mconf/mconf-web-caphub
* mconf-web:production setup:migrate_v2
