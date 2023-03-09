1. Register your WordPress website with ITS so that it is allowed to use UH Logins:
   [https://uhawaii.atlassian.net/wiki/spaces/UHIAM/pages/13403115/Web+App+Registration+Form](https://uhawaii.atlassian.net/wiki/spaces/UHIAM/pages/13403115/Web+App+Registration+Form)

   _(If you are planning on integrating UH Groupings, make sure to select `Authentication plus additional information is required` when filling out the form (in order to have access to the `uhReleasedGroupings` attribute)._

1. Install and activate the [Authorizer plugin](https://wordpress.org/plugins/authorizer/) on your WordPress site:
   1. Navigate to `WordPress Dashboard > Plugins > Add New`.
   1. Search for `authorizer`, click `Install Now` and then `Activate` on the Authorizer card.
[[images/add-plugin-authorizer.png]]

1. Configure Authorizer to use UH Logins (CAS) to provide authentication:
   1. Navigate to `WordPress Dashboard > Authorizer > External Service`.
   1. Configure the following options:
      - __CAS logins__: :ballot_box_with_check: Enable CAS Logins
      - __CAS custom label__: `your UH Login`
      - __CAS server hostname__: `authn.hawaii.edu`
      - __CAS server port__: `443`
      - __CAS server path/context__: `/cas`
      - __CAS server version__: `SAML_VERSION_1_1`
      - __CAS attribute containing email address__: `uhEmail`
      - __CAS attribute containing first name__: `givenName`
      - __CAS attribute containing last name__: `sn`
      - __CAS attribute update__: :ballot_box_with_check: Update first and last name fields on login
[[images/configure-cas.png]]

1. Configure Authorizer to either allow anonymous users to see the site, or, as shown in the screenshot below, restrict access to only logged in users to all but a chosen set of __Public__ pages:
   1. Navigate to `WordPress Dashboard > Authorizer > Public Access`.
   1. Configure the following options:
      - __Who can view the site?__: :radio_button: Only logged in users can see the site
      - __What pages (if any) should be available to everyone?__: _(Choose your Public pages here)_
      - __What happens to people without access when they visit a private page?__: :radio_button: Send them to the login screen
[[images/configure-private.png]]

1. Configure Authorizer to automatically create accounts for everyone logging in via UH Logins. 
   1. Navigate to `WordPress Dashboard > Authorizer > Login Access`.
   1. Configure the following option:
      - __Who can log into the site?__: :radio_button: All authenticated users
[[images/configure-logins-allow-all.png]]
      - _(Alternatively, you can configure Authorizer to notify an administrator when a new user logs in, and manually approve them.)_

1. Save your changes.
