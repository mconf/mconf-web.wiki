[MailCatcher](http://mailcatcher.me/) is a gem used to "capture" emails and shows them in a simple interface. Very useful when modifying emails in development.

Install it:

```bash
$ bundle install
$ rbenv rehash
```

Run it:

```bash
$ mailcatcher
```

From a VM set up with Vagrant, run it with:

```bash
$ mailcatcher --http-ip=0.0.0.0
```

Configure the application with the following SMTP configurations:

* SMTP sender: anything, as long as it's a valid e-mail
* SMTP domain: `localhost`
* SMTP port: `1025`

Run the resque workers and the scheduler:

```bash
$ bundle exec rake resque:work QUEUE="*"
$ bundle exec rake resque:scheduler
```

Now all emails sent by Mconf-Web will go to the SMTP server created by MailCatcher and will be available on its interface at [http://localhost:1080/](http://localhost:1080/).