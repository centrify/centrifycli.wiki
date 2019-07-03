Before Centrify CLI can use OAuth against the service, the service must be configured.  This requires a few steps:

## Add the OAuth Web App
* In the management console, Select Apps -> Web Apps, then Click 'Add Web Apps'
* Select Custom, search for and add OAuth Client.
* Update Settings of the OAuth Client App:
  * Under Settings Tab:
    * Application ID: Set to "CentrifyCLI" (Centrify CLI defaults to this value).
  * Under General Tab:
    *  Issuer: Set to your fully-qualified tenant URL. E.g. https://myco.mycentrify.com/
    * Client ID Type: Confidential
    * Uncheck the Must be OAuth Client checkbox. (Or you can create a special cloud OAuth user just for this purpose.)
  * Under Tokens Tab:
    * Check 'Client Credentials' under 'Auth Methods'. You can uncheck other 'Auth Methods' if desired.
    * You can accept the defaults or change the token lifetime. To reduce re-authentication (which requires human intervention), you may prefer a longer token lifetime.
  * Under Scope Tab:
    * Add a scope named "centrifycli".  That is the only scope the application will look for.  The "REST Regex" is the pattern you wish to enable for the Centrify CLI; documentation is at https://developer.centrify.com/reference.   For example, a scope of ".*" will enable all API calls, while "UserMgmt/.*" would restrict calls to just the User Management section. Security best practice recommends this setting be the minimal set of APIs needed.
  * Under Permissions Tab:
    * Add users that will need OAuth token access; default permissions are fine.
* Save the application