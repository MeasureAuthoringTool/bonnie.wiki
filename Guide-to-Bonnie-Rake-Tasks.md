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
