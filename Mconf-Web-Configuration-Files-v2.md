_<font color=red>Note: this is a currently draft</font>_

These instructions are targeted for the new version of Mconf-Web currently in the branch [`branch-v2`](https://github.com/mconf/mconf-web/tree/branch-v2).

## Configuring the database (`database.yml`)

The database is configured in the file `config/database.yml`. This is a standard configuration file used by Rails applications, so you can find plenty of resources about it on the Internet (for example, [this page](http://guides.rubyonrails.org/getting_started.html#configuring-a-database)).

You can also take a look at the examples in our repository:

* [Default example](https://github.com/mconf/mconf-web/blob/master/config/database.yml.example): Uses MySQL for all environments (recommended);
* [SQLite3 example](https://github.com/mconf/mconf-web/blob/master/config/database.yml.sqlite.example): Example on how to use SQLite3.

## Configuring the application (`setup_conf.yml`)

This file contains configurations that are used to populate the database the first time you set up your application. Most of the attributes you can set in it are **optional**: if you don't configure it default values will be used and you will be able to edit them using [[Mconf-Web's management page|Mconf-Web-Configuring-the-Website]].

Remember to keep the file indented and formatted as it is. Its format and structure have semantic meaning, so you shouldn't change them.

Read the comments in the file. If you don't understand what some of the attributes are used for, don't set them. Setting only the attributes for the **admin user** is enough, you can then use this user to log into the application and change the rest of the configurations.

For more information about the available configuration attributes, see [[Mconf-Web's management page|Mconf-Web-Configuring-the-Website]].
