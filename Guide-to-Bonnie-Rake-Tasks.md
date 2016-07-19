# Guide to Bonnie Rake Tasks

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
