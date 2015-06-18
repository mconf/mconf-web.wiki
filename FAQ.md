Our goal with this page is to have a central place where people can easily find tips and solutions to **technical problems** related to Mconf. If you did not find here what you were searching, contact us at our mailing list (mconf-dev@googlegroups.com) and we will try to answer your question and also improve this page.


&rarr; _These instructions are for Mconf-Web version 0.8, even though some can be adapted to work with the new version of Mconf-Web_.

### Emails are not being sent

At first you should try to understand how emails are sent in Mconf-Web:

The `site` table has several columns that store the information about your SMTP account. You can configure them in the [management page](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Configuring-the-Website). This email will be used to send all emails from within Mconf-Web. Currently only you can use an SMTP account, including Gmail accounts.

When an email needs to be sent, a "job" is stored in the database and an external process (a gem called `delayed_job`) will read the job and deliver the email. This process is monitored by another gem called `god`, that is also responsible for starting/stoping it. So you don't ever need to deal with `delayed_job` directly, only with `god`.

To know how to use `god`, see [this page](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-Install-God). Once you have it installed, you can try to stop it, restart and check the log in case of errors:

```bash
sudo /etc/init.d/god terminate
sudo /etc/init.d/god start
```

This is the default log file for `god`. It is created when `god` is executed by the script /etc/init.d/god:

```bash
tail -100 /var/log/god.log
```

Also, sometimes `god` might start but `delayed_job` won't. You can see the `delayed_job` log files at:

```bash
~/mconf-web/current/log/god_delayed_job.0.log
~/mconf-web/current/log/god_delayed_job.1.log
```

The directories where these files are located are defined in `delayed_job`'s config file. You can see this file [on our GitHub page](https://github.com/mconf/mconf-web/blob/master/config/god/delayed_job.god) and in your machine it should be at:

```bash
/etc/god/conf.d/delayed_job.god
```

Check if the file it is correct.

The way this script starts `delayed_job` is with a command like this:

```bash
cd /home/mconf/mconf-web/current; /usr/bin/env RAILS_ENV=production bundle exec script/delayed_job --pid-dir=/home/mconf/mconf-web/current/tmp/pids -i 0 start
```

You can try to run this command to see what happens, it should otuput the error (if any) in the console. This is executed with the user `mconf`.

If it doesn't work, there is an even simpler version of it:

```bash
cd /home/mconf/mconf-web/current
/usr/bin/env RAILS_ENV=production bundle exec script/delayed_job start
```

Also, make sure that your application's `.rvmrc` file is trusted ([more details here](https://rvm.io/workflow/rvmrc/)), otherwise delayed_job might not start:

```bash
rvm rvmrc trust ~/mconf-web/current/.rvmrc
```

If you're in a **development** environment, you don't need `god`. Just run `delayed_job` with:

```bash
bundle exec script/delayed_job -n 2 start
```

If you're using **Capistrano**, whenever you update the code in your deployment server, `delayed_job` will be restarted to reload the modified code. You can also use some rake tasks to check whether `delayed_job` is working or not:

```bash
cap production rake:invoke TASK=jobs:queued # prints the queued jobs
```

### Advanced commands

In rails console (`RAILS_ENV=production bundle exec rails s`):

```ruby
# find how many jobs are in the queue
Delayed::Job.find(:all).count
# retry a single job
Delayed::Job.find(:all)[0].payload_object.perform
# for all jobs
Delayed::Job.find(:all).each { |j|
  begin
    j.payload_object.perform
  rescue Exception => e
    puts e.inspect
  end
}
# remove a job
Delayed::Job.find(:all)[0].destroy
```

### Wrong username and/or password for MySQL

The following box shows an example of an error that occurs when your Mysql2 user and/or password are wrong and you're trying to setup Mconf-Web. The following error has happened trying to setup a production environment using the wrong database password for the user "root".

```bash
Couldn't drop mconf_production : #<Mysql2::Error: Access denied for user 'root'@'localhost' (using password: YES)>
* Running the task: db:create
Access denied for user 'root'@'localhost' (using password: YES).
Please provide the root password for your mysql installation
```
The database username and password are configured in the file `config/database.yml`. See more about this file [[at this page|Mconf-Web-Setup-Conf]].

If you haven't set up a password for mysql yet, you can do it with:

```bash
mysqladmin -u root password "NEW-PASSWORD"
```
Or, in case you want to change the password:

```bash
mysqladmin -u root -p password "NEW-PASSWORD"
```

### OpenSSL::SSL::SSLError

If you see an error similar to the one below in your application's log file, you are probably accessing the application using HTTP but SSL is enabled in your site (or the opposite).

```bash
OpenSSL::SSL::SSLError (SSL_connect returned=1 errno=0 state=SSLv2/v3 read server hello A: unknown protocol)
```

To fix it, go to your application's directory and open the rails console:

```bash
cd /var/www/mconf-web/current
RAILS_ENV=production bundle exec rails c
```

And then run:

```bash
Site.current.update_attributes(:ssl => false)
```

If you're seeing this error in a background job (e.g. when trying to send an email), the flag you should set to false is `smtp_use_tls`:

```bash
Site.current.update_attributes(:smtp_use_tls => false)
```

Then remember to restart your application and all background jobs to make sure the change is applied.


### Problems related to Capistrano

#### Net::SSH::AuthenticationFailed

If you're getting the an error similar to the following:

```bash
connection failed for: 127.0.0.1 (Net::SSH::AuthenticationFailed:mconf)
```

You're probably trying to setup a production environment and there's a problem in the SSH connection between your development and production environments, since Capistrano can't establish a connection.

The most common error is that you're trying to deploy using an user that doesn't exists in your server. Take a look at the file `config/deploy/conf.yml` and check the user configured to be used to deploy.
For instance, in case you're using the BigBlueButton VM you should change the "user" parameter to "firstuser", the default user in this VM.

It's also possible that you're typing the wrong password or that the ssh keys are wrong (in case you're using them).

See more details at [this page](https://github.com/mconf/mconf-web/wiki/Mconf-Web-Deployment-with-Capistrano#detailed-information).