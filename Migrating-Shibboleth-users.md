# Migrating shibboleth users

After 2e3128fed15 Mconf Web uses the EPPN (education-person-principal-name) configured in the site to identify Shibboleth users uniquely. Before this commit it used the email field. If your application has the `shib_email_field` and a `shib_principal_name_field` configured [this migration]() should run with no problems the next time you migrate your database and leave everything on a working state.

If the migration is unable to do this automatically you'll see an error message and should proceed to the next sections in this page to troubleshoot the problem. The migration will still exit successfully so this error message can be ignored if you're not using Shibboleth at all in your application.

## You don't seem to have shibolleth configured. This migration will be skipped.

If even with a working shibboleth setup you see this message:

   You don't seem to have shibolleth configured. This migration will be skipped.

You probably haven't configure a Shibboleth EPPN field in your Mconf-Web installation. So as an admin go to `http://yourmconfwebhost/site` and configure the correct EPPN field in the shibboleth section. After this you'll have to manually migrate your shibboleth tokens to use the EPPN field instead of email, see the next section.

Finally note that sometimes the user email in a shibboleth install is used as the EPPN so the migration process will not be necessary if this is the case and your site is configured correctly.

## Migrating data with the `shib:migrate_tokens` rake task

