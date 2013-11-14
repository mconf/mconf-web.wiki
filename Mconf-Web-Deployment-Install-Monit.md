_This page is part of the Mconf-Web deployment guide described in [[this page|Mconf-Web-Deployment-Manual]]._

_<font color=red>Note: this is a currently draft</font>_

[Monit](http://mmonit.com/monit/) is a tool for managing and monitoring processes in UNIX systems. It is installed as packages in your server and configured to monitor some processes needed by Mconf-Web. Monit will make sure all processes related to Mconf-Web are running, and it's your job to make sure that Monit is always running.

Install monit:

```bash
$ sudo apt-get install monit
```

You shouldn't have problems regarding the version of Monit being used, but, for a reference, these instructions have been tested with Monit 5.3.2.

The configuration files Mconf-Web uses for Monit are found in the application's folder `config/monit/`. We will simply include these files in Monit's configuration file, so they are loaded when monit starts. First, open the configuration file with an editor:

```bash
$ sudo vim /etc/monit/monitrc
```

Change the monitoring interval to 1 minute (it usually defaults to 2 minutes):

```
set daemon 60
```

Then add the configuration files:

```bash
sudo curl https://raw.github.com/mconf/mconf-web/branch-v2/config/monit/delayed_job.monitrc -o /etc/monit/conf.d/delayed_job.monitrc
sudo curl https://raw.github.com/mconf/mconf-web/branch-v2/config/monit/resque_workers.monitrc -o /etc/monit/conf.d/resque_workers.monitrc
```

Notice that these files contain the path to the application and the user/group that should be used to run the processes. They are set to use the default folder (`/var/www/mconf-web/current`) and user/group (`mconf:mconf`), but **you should always check them to see if they fit your environment**!


## Managing Monit: start, stop, log files

To start and stop Monit you can simply run:

```bash
$ sudo /etc/init.d/monit stop
$ sudo /etc/init.d/monit start
```

Be aware that stopping Monit will *not* stop the processes it monitors. You have to stop them individually before or after stopping Monit. When you start Monit, however, all processes are started. Monit is also started automatically when your server is started, so all processes will automatically be started.

You can check if the processes being monitored are running with:

```bash
$ ps aux | grep -e delayed_job -e resque
```

The response you get should include the processes in the example output below:

```
mconf  13082  0.0 10.5 944220 106708 ?  Sl  Nov08  1:06 resque-1.25.1: Waiting for bigbluebutton_rails
mconf  13291  0.0 11.3 952356 115136 ?  Sl  Nov08  1:46 delayed_job
```

To start or stop the processes individually, use:

```bash
# for resque workers: all of them
$ sudo monit -g resque_workers start
$ sudo monit -g resque_workers stop

# for delayed job
$ sudo monit start delayed_job
$ sudo monit stop delayed_job

# for all services
$ sudo monit start all
$ sudo monit stop all
```

If any of the commands above fail with the message `monit: Cannot connect to the monit daemon. Did you start it with http support?`, you need to enable http support on Monit's config file. Open the configuration file at `/etc/monit/monitrc`. Search for a section similar to the one below and uncomment it:

```
set httpd port 2812 and
   use address localhost  # only accept connection from localhost
   allow localhost        # allow localhost to connect to the server and
```

### Log files

Monit's log file is located at `/var/log/monit.log`. The log files for the processes it monitors are at:

```bash
/var/www/mconf-web/current/log/delayed_job.log

# there might be more than one file for resque, one for each queue Mconf-Web uses, hence the '*'
/var/www/mconf-web/current/log/resque_worker_*.log
```
