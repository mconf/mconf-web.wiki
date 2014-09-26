_This page is part of the Mconf-Web deployment guide described in [[this page|Mconf-Web-Deployment-Manual]]._

[Whenever](https://github.com/javan/whenever) is a gem that helps you configure the crontab. The tasks are specified in the file [config/schedule.rb](https://github.com/mconf/mconf-web/blob/latest/config/schedule.rb) and then Whenever is used to generate the crontab.

The gem Whenever will already be installed with the other gems when you run `bundle install`, so you just need to use it.

## Updating the crontab

To update the crontab, go to your Mconf-Web directory and run the comman below. It will not override your crontab, only update it with Mconf-Web's entries.

```bash
$ RAILS_ENV=production bundle exec whenever --update-crontab
```

Then look at your crontab with the command below to check if was actually updated:

```bash
$ crontab -l
```

## Whenever with RVM

When using Whenever with RVM, you should add the following line to your `~/.rvmrc`. If the file doesn't exist, create it.

```bash
rvm_trust_rvmrcs_flag=1
```

This prevents cron tasks from failing when trying to read the `.rvmrc` files. For more information check Whenever's [readme file](https://github.com/javan/whenever/blob/master/README.md).