# Migrating shibboleth users

As a fix for [bug 1404](http://dev.mconf.org/redmine/issues/1404) Mconf Web uses the EPPN (eduPerson-principalName) configured in the site to identify Shibboleth users uniquely. Before this commit it used the email field. If your application has the `shib_email_field` and a `shib_principal_name_field` configured [this migration]() should run with no problems the next time you migrate your database and leave everything in a working state.

If the migration is unable to do this automatically you'll see an error message and should proceed to the next sections in this page to troubleshoot the problem. The migration will still exit successfully so this error message can be ignored if you're not using Shibboleth at all in your application.

## You don't seem to have shibolleth configured. This migration will be skipped.

If even with a working shibboleth setup you see this message:

    You don't seem to have shibolleth configured. This migration will be skipped.

You probably haven't configure a Shibboleth EPPN field in your Mconf-Web installation. So as an admin go to `http://yourmconfwebhost/site` and configure the correct EPPN field in the shibboleth section. After this you'll have to manually migrate your shibboleth tokens to use the EPPN field instead of email, see the next section.

Finally note that sometimes the user email in a shibboleth install is used as the EPPN so the migration process will not be necessary if this is the case and your site is configured correctly.

## Migrating data with the `shib:migrate_tokens` rake task

If the automatic rails migration failed and you have correctly updated your site's configuration to use your Shibboleth server EPPN you can migrate the users yourself with this rake task. **This task is also here to migrate all your users if you ever NEED to change the EPPN field in your shibboleth configuration**.

The task can be run as `shib:migrate_tokens[old_field,new_field]`, so to migrate from using `Shib-inetOrgPerson-mail` to using `Shib-eduPerson-eduPersonPrincipalName` you run it as:

```
 $ bundle exec rake shib:migrate_tokens[Shib-inetOrgPerson-mail,Shib-eduPerson-eduPersonPrincipalName]
```

This process should be reversible **if both the fields you're using are unique in your shibboleth server** so you can revert the process with:

```
 $ bundle exec rake shib:migrate_tokens[Shib-eduPerson-eduPersonPrincipalName,Shib-inetOrgPerson-mail]
```

#### Dealing with errors

Both the rails migration and this rake task print the print success and failure messages for each migrated user. If there are any errors you'll have to manually find out what's wrong. Possible reasons are:

##### * Failed to migrate token #123 'Identifier has already been taken'

The email field being used before this change in MconfWeb was not unique and switching to the EPPN exposed some users which were duplicated, possibly because a user edited his email in the federation side. It's up to a site admin to contact the users and find out which of the two accounts is the correct one and manually delete one and keep the other.

##### * Failed to migrate token #123 ''

If this happens it's probably because the new EPPN field you configured for the site wasn't present on the federation when old users registered for Mconf and thus we don't have it on the database. Unfortunatelly there's nothing that can be done on Mconf's side and you'll have to come up with a custom solution to migrate your old shibboleth users to use the newest field.