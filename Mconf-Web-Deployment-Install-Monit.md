_This page is part of the Mconf-Web deployment guide described in [[this page|Mconf-Web-Deployment-Manual]]._

_<font color=red>Note: this is a currently draft</font>_

[Monit](http://mmonit.com/monit/) is a tool for managing and monitoring processes in UNIX systems. It is installed as packages in your server and configured to monitor some processes needed by Mconf-Web. Monit will make sure all processes related to Mconf-Web are running, and you should make sure monit is always running.

Install monit:

```bash
$ sudo apt-get install monit
```

The configuration files Mconf-Web uses for Monit are found in the application's folder `config/monit/`. We will simply include these files in Monit's configuration file, so they are loaded when monit starts. First, open the configuration file with an editor:

```bash
$ sudo vim /etc/monit/monitrc
```

Change the monitoring interval to 1 minute (it usually defaults to 2 minutes):

```
set daemon 60
```

Then add the following lines at the bottom of the file:

```
include /var/www/mconf-web/current/config/monit/delayed_job.monitrc
include /var/www/mconf-web/current/config/monit/resque.monitrc
```

Notice that these files, `delayed_job.monitrc` and `resque.monitrc`, contain the path to the application and the user/group that should be used to run the processes. They are set to use the default folder (`/var/www/mconf-web/current`) and user/group (`mconf:mconf`), but **you should always check them to see if they fit your environment**!

## Managing Monit: start, stop, log files

To start and stop Monit you can simply run:

```bash
$ sudo /etc/init.d/monit stop
$ sudo /etc/init.d/monit start
```

You can check if the processes it monitors are running with:

```bash
$ ps aux | grep delayed_job
$ ps aux | grep resque
```

Monit's log file is located at `/var/log/monit.log`. The log files for the processes it monitors are at:

```bash
/var/www/mconf-web/current/log/delayed_job.log

# there might be more than one file for resque, one for each queue Mconf-Web uses, hence the '*'
/var/www/mconf-web/current/log/resque_worker_*.log
```


## TODO:

* Specify Monit's version
* start/stop specific services
