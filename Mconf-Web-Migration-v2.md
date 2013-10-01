_<font color=red>Note: this is a currently draft</font>_

Notes on the migration to version 2:

* The format of `setup_conf.yml` changed, it has to be adjusted locally or the migration will fail.
* All logos will be moved to a new folder, but the old folder will still be there at `/public/logos/`.
* Move the application from `~/mconf-web/` to `/var/www/mconf-web/`.
  * _TODO: what has to be updated? config files? apache, god, delayed job, etc._
* New version of ruby: `1.9.3-p194`
* Rbenv to replace RVM
  * Set specific versions for bundler **and** rubygems