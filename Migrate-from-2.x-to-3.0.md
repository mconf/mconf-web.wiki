***
THIS IS A DRAFT
***

### Upgrade the configuration files

The configuration files moved from:

* `config/setup_conf.yml`: Application configurations and seed data.
* `config/database.yml`: Database configurations.

To:

* `config/seeds.yml`: Seed data only.
* `.env.*`: Application configurations, including database. `.env` is used in all environments, while `.env.development` is used only in development, `.env.test` only in test, and `.env.production` only in production.

Open the new files and move the configurations from the old files accordingly.

If you don't want to replace `config/seeds.yml`, you can create a `config/seeds.local.yml`, that will take precedence when loading configurations. The same works for `.env` files, you can have `.env.production.local`, for example.
All local files are excluded from git, so use them for configurations only necessary for your local machine when developing or your server when deploying.

To see all available configurations, look at `.env.development`.