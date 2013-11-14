_This page is part of the Mconf-Web deployment guide described in [[this page|Mconf-Web-Deployment-Manual]]._

These instructions are targeted for the new version of Mconf-Web currently in the branch [`branch-v2`](https://github.com/mconf/mconf-web/tree/branch-v2).

_<font color=red>Note: this is a currently draft</font>_

[Whenever](https://github.com/javan/whenever) is a gem that helps you configure the crontab. The tasks are specified in the file [`config/schedule.rb`](https://github.com/mconf/mconf-web/blob/latest/config/schedule.rb) and then Whenever is used to generate the crontab entries. The gem will already be installed with the other dependencies when you run `bundle install`, so you just need to use it.

## Updating the crontab

To update the crontab, go to your Mconf-Web directory and run the command below. It will not override the custom entries you might have on your crontab, only update it with Mconf-Web's entries.

```bash
$ cd /var/www/mconf-web/current
$ RAILS_ENV=production bundle exec whenever --update-crontab
```

Then look at your crontab with the command below to check if was actually updated:

```bash
$ crontab -l
```
