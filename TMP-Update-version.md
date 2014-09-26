&rarr; _Note: This is kept here for internal documentation only, but it is not recommended to be used and is probably outdated!_

## Update

At first, update your repository and checkout the version you want:

```bash
$ cd ~/mconf-web/current
$ git pull
$ git checkout v0.7  # go to version 0.7
```

You can use the branch `latest` that will always point to the latest version:

```bash
$ git checkout latest
$ git pull origin latest
```

Update the dependencies:

```bash
$ git submodule update
$ bundle install --without=development test
```

Migrate the database:

```bash
$ RAILS_ENV=production bundle exec rake db:migrate
```

Update the crontab:

```bash
$ RAILS_ENV=production bundle exec whenever --update-crontab
```

There are also other files that might need to be updated, such as the configuration files for `god`, that will not be configured with the commands above. To check if you need to do any extra work, check the update notes in the [[changelog page|RoadMap]].

Restart the web server as described in the previous section.
