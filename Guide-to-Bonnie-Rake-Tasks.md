## General

Rails rake tasks are by default run against the development database; to run a rake task against a different environment such as production add RAILS_ENV=&lt;environment&gt;, for example

    bundle exec rake bonnie:db:resave_measures RAILS_ENV=production 

## Granting and Revoking Access

Rake tasks can be used to grant and revoke access to the admin role (used for administering the site), the portfolio role (used for creating sets of test patients across measures, such as for Cypress test decks), the dashboard role (which makes the complexity and change dashboard available to a user) and the dashboard_set role (which makes all measures loaded in a user account available on the complexity and change dashboard). The various tasks include

    bundle exec rake bonnie:users:grant_admin EMAIL="<user-email>"
    bundle exec rake bonnie:users:revoke_admin EMAIL="<user-email>"

    bundle exec rake bonnie:users:grant_portfolio EMAIL="<user-email>"
    bundle exec rake bonnie:users:revoke_portfolio EMAIL="<user-email>"

    bundle exec rake bonnie:users:grant_dashboard EMAIL="<user-email>"
    bundle exec rake bonnie:users:revoke_dashboard EMAIL="<user-email>"

    bundle exec rake bonnie:users:grant_dashboard_set EMAIL="<user-email>"
    bundle exec rake bonnie:users:revoke_dashboard_set EMAIL="<user-email>"

## Moving Measures Between Accounts

It's possible to move a measure from one user account to another, moving all test patient records and copying all value sets:

    bundle exec rake bonnie:users:move_measure SOURCE_EMAIL="<source-user-email>" DEST_EMAIL="<destination-user-email>" CMS_ID="<measure-cms-id>"

## Exporting a User's Test Patient Record Spreadsheets

Users can export their test patient data with corresponding calculation results in excel format using the web interface; there's a rake task that allows the same spreadsheets to be generated for a user account, one spreadsheet per measure:

    bundle exec rake bonnie:users:export_spreadsheets USER_EMAIL="<user-email>"

The measures are exported into files with the name &lt;measure-cms-id&gt;.xlsx

## Resetting a Database and Loading Basic Data

For development or demonstration purposes it can be useful to reset a Bonnie database and populate it with some basic data:

    bundle exec rake bonnie:db:reset

This can be limited to a smaller set of data by using the DEMO flag

    bundle exec rake bonnie:db:reset DEMO=true

This task clears all existing data and populates the database with a single user account with some measures loaded:

    Username: bonnie@example.com
    Password: b0nn13

## Re-run Measure Post-save Processing Steps

When measures are saved, some actions are completed triggered by the save just prior to writing the measure to the database, such as calculating measure complexity. This rake task re-saves all measures in the database:

    bundle exec rake bonnie:db:resave_measures

Note that this does not regenerate the measure calculation JavaScript, to do that see the reset_js task.

## Backup the Bonnie Database

The contents of a Bonnie MongoDB database can be dumped to a backup file using

    bundle exec rake bonnie:db:dump

This can be used for creating snapshots for, say, debugging or as part of a regular backup process. If used as part of a regular backup process there's a companion rake task that prunes the database dumps, keeping daily snapshots for the most recent month but deleting older files so as to only keep weekly snapshots for older backups:

    bundle exec rake bonnie:db:prune_dumps

## Regenerating Measure JavaScript

QDM logic based measures are calculated in Bonnie by generating executable JavaScript based on the measure logic, which then gets run against patient data. This JavaScript is automatically created when a Measure is loaded into Bonnie, and is cached on the Measure object, since once generated it does not normally need to change. There are some circumstances where the measure logic JavaScript needs to be regenerated, such as when a bug is fixed in the actual generation code. To regenerate the JavaScript for all measures in the database, run

    bundle exec rake bonnie:measures:reset_js

The reset_js rake task combines two other tasks for clearing the JS and generating the JS, which can be invoked individually if desired:

    bundle exec rake bonnie:measures:clear_js
    bundle exec rake bonnie:measures:pregenerate_js

Note that if a measure does not have JS, it will be created and cached the next time that measure is used within Bonnie.
