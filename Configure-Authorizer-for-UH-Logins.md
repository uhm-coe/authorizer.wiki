1. Install and activate the [Authorizer plugin](https://wordpress.org/plugins/authorizer/) on your WordPress site:
[[images/add-plugin-authorizer.png]]

1. Configure Authorizer to use UH CAS as an external service providing authentication:
[[images/configure-cas.png]]

1. Configure Authorizer to either allow anonymous users to see the site, or, as shown in the screenshot below, restrict access to only logged in users to all but a chosen set of __Public__ pages:
[[images/configure-private.png]]

1. Configure Authorizer to automatically create accounts for everyone logging in via CAS. _(Alternatively, you can configure Authorizer to notify an administrator when a new user logs in, and manually approve them.)_
[[images/configure-logins-allow-all.png]]

1. Save your changes.
