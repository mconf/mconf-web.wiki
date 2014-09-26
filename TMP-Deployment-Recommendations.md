* Always use the prefix `RAILS_ENV=production bundle exec` when running ruby/rails commands on your server. It will make sure the commands will run in the right environment (`production`) and with the correct dependecies. For example:

    ```bash
$ RAILS_ENV=production bundle exec rails console
$ RAILS_ENV=production bundle exec rake db:migrate
    ```