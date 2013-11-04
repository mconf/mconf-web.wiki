## Sending emails in development

E-mails are sent by `delayed_job`, so you must run it's daemon:

```bash
$ rake jobs:clear                 # if you don't clear, all emails stored in the delayed_job table will be sent
$ script/delayed_job start        # start 1 daemon
$ script/delayed_job stop         # to stop the daemon later
```

## Updating the list of meetings:

_<font color=red>Note: only for the new version of Mconf-Web, see [`branch-v2`](https://github.com/mconf/mconf-web/tree/branch-v2)</font>_

Meetings in Mconf-Web are instances of the model `BigbluebuttonMeeting`.

BigbluebuttonRails uses [resque](https://github.com/defunkt/resque) to schedule workers that will created meetings when a user joins a room. These workers run in background, and need resque to be triggered for then to actually work:

```bash
$ rake resque:work QUEUE='*'
```

Read more at [BigbluebuttonRails README](https://github.com/mconf/bigbluebutton_rails/blob/master/README.rdoc#updating-the-list-of-meetings).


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