## Sending emails in development

E-mails are sent by `resque`, so you must run its daemon:

```bash
$ QUEUE="*" bundle exec rake resque:work
$ bundle exec rake resque:scheduler
```

## Updating the list of meetings:

Meetings in Mconf-Web are instances of the model `BigbluebuttonMeeting`.

BigbluebuttonRails uses [resque](https://github.com/defunkt/resque) to schedule workers that will created meetings when a user joins a room. These workers run in background, and need resque to be triggered for then to actually work:

```bash
$ rake resque:work QUEUE='*'
```

Read more at [BigbluebuttonRails README](https://github.com/mconf/bigbluebutton_rails/blob/master/README.rdoc#updating-the-list-of-meetings).

## Using a fake LDAP server on development

There's a rake task called `ldap:server` which after invoked starts a LDAP server in localhost with the same config options as the ones in your database.

```bash
$ bundle exec rake ldap:server
```

By default there's only one registered user with login/password `mconf/mconf`.

You can supply a port number with:

```bash
$ bundle exec rake ldap:server[4141]
```

If not present it will use the port configured for the website or 1389.

## Using ruby with rbenv

You can easily replace RVM by [rbenv](https://github.com/sstephenson/rbenv).

First make sure you remove RVM (`rvm implode`) and all references to it. Then install rbenv following the guide at their GitHub page.

Install the target ruby (check on [`.ruby-version`](https://github.com/mconf/mconf-web/blob/master/.ruby-version) the version you should install):

```bash
$ rbenv install 1.9.2-p290
$ rbenv rehash
```

Install `bundler`:

```bash
$ gem install bundler
```

And then use `bundle exec` **always** when running ruby commands, for example:

```bash
$ bundle exec rake db:migrate
$ bundle exec rails server
```

rbenv has no gemsets as used in RVM, so you bundler is used to keep track of the gems and the versions that should be used.
