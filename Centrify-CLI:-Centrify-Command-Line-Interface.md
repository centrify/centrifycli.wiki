# Overview
Centrify CLI (ccli) provides a command line interface to the Centrify REST API.  Significant features include:
* List and search of Centrify API Endpoints
* JSON Schemas for of Centrify API Endpoints
* Handling of Authentication via OAuth or user/password

## General Usage
Each invocation requires a command and optional parameters.

### Commands
There is one command per invocation.  It must be the first parameter, with no prefacing punctuation, such as `ccli listConfig`

* Running an API
  * Specify the API Path as documented at https://developer.centrify.com/reference, e.g. `/UserMgmt/GetUserInfo`

* Saving/Loading default configurations
  * listConfig: List the current config from {UserHome}centrifycli.config.  This is a JSON file you can edit directly also.
  * saveConfig: Saves the current parameters, including connection parameters, to {UserHome}centrifycli.config.  These parameters are loaded by default for subsequent runs.
  * listProfiles: List the current server profiles from {UserHome}/centrifycli.servers.  This is a JSON file you can edit directly also.
  * saveProfile: Saves the current connection parameters to the {UserHome}/centrifycli.servers file.  Useful primarily to create an example file for subsequent editing.

* OAuth
  * requestToken: Retrieve an OAuth token from the Centrify server, using provided credentials.
  * saveToken: Requires -token <token>, used to write the token to centrifycli[.profile].token

* REST APIs Information
  * listAPIs: Lists the callable endpoints known by the current (embedded or referenced API) list, each with a short description and the JSON schema.
  * findAPI _searchword_: Similar to listAPIs, but filters for _searchword _in the path or description.
  * updateAPIs: Force refresh of the cached Centrify API list (this will occur automatically when cached data is sufficiently out of date).

* Miscellanous
  * version: Show Centrify CLI and cloud versions.
  * help: Display help.

### Options
Options are generally... optional.  There may be several ways to accomplish the same goal, using different options.  For example, authentication could be by username/password in the command line, or in the config file, or as specified in a server profile, or via OAuth token at the command line or in the token file.  Similarly, an API command may not require any parameters, but if it does, the JSON input could be specified on the command line, or in a file named on the command line, or piped in via stdin as specified on the command line.

Most options can be saved in the configuration files centrifycli.config and centrifycli.servers.

<table>
        <tr><th width="30%">Option</th><th>Description</th></tr>
        <tr><td colspan="2"><b>Connection And Destination</b></td></tr>
        <tr><td>-url | --url              </td><td>Centrify service URL.</td></tr>
        <tr><td>-t | --timeout            </td><td>Time in seconds to wait for responses, default: 60.  -1 is infinite (although the service times out after 5 minutes.)</td></tr>
        <tr><td colspan="2"><b>Centrify REST API JSON Input (in order of precedence)</b></td></tr>        
        <tr><td>-i | --stdin              </td><td>Read JSON from STDIN for the command.  Without this, pipes/stdin are ignored.</td></tr>
        <tr><td>-j | --json               </td><td>Json from signle command line argument</td></tr>
        <tr><td>-f | --file               </td><td>Load JSON from specified file.</td></tr>
        <tr><td>-ja | --jarg              </td><td>Build JSON from one or more command line args</td></tr>
        <tr><td colspan="2"><b>Authentication</b></td></tr>
        <tr><td>-u | --user               </td><td>Authorized user (oauth or interactive) to run the command as.</td></tr>
        <tr><td>-pw | --password          </td><td>User secret (OAuth) or password (interactive).</td></tr>
        <tr><td>-token | --token          </td><td>OAuth Token or response URI.  Enclose in quotes.  Can be saved to config with saveToken command.</td></tr>
        <tr><td>-app | --appid            </td><td>OAuth application ID.</td></tr>
        <tr><td colspan="2"><b>Configuration</b></td></tr>        
        <tr><td>-p | --profile            </td><td>Profile name to load/save.</td></tr>
        <tr><td>-s | --silent             </td><td>Only display REST/error output, no progress/troubleshooting text.</td></tr>
        <tr><td>-o | --overwrite          </td><td>Enable overwrite the current configuration/default profile on save.</td></tr>
        <tr><td>-savepw | --savepassword  </td><td>Persist password in (clear text) to config/profile when saved (not recommended).</td></tr>
        <tr><td>-? | -h | --help          </td><td>Show help information.</td></tr>
        <tr><td colspan="2"><b>Internal (not generally needed)</b></td></tr>        
        <tr><td>-apilist | --apilist      </td><td>Overrides the cached API list with an external one.  This is a file containing Swagger output.</td></tr>
</table>

## Files and Directories
Centrify CLI looks in the user's home directory for its saved configuration.
* `centrifycli.config` contains saved configuration, including default profile.
* `centrifycli.servers` contains any custom saved server profiles, facilitating switching between several accounts or servers.
* `centrifycli.swagger.json` contains the cached Centrify REST API information.
* `centrifycli[.profile].token` contains the saved OAuth token (default or per profile where '[.profile]' is replaced by the profile nickname).

The first three are JSON text files, the .config and .servers files can be hand edited. the .token files are text files holding the token, which is over 600 somewhat-random characters. This file is precisely the same as copying the portion of the redirect URL between 'access_token=' and the subsequent ampersand into a text file.
    
### Precedence of Settings
There are _several_ possible sources of configuration values.  They are processed in the following order:
* `centrifycli.config` for general configuration and the default Profile.
* The command-line may specify a <code>profile</code> from the `centrifycli.servers` file; if so, the profile is loaded and replaces the default profile from <code>config</code>.
* The command-line may have individually-specified values; those override everything else (are processed last).

## Authentication
Most operations require authentication against a remote server.  This can be done via OAuth Token or user/password.  In either case, the values can be:
* Passed in on the command line (and saved to configuration).
* Loaded from configuration.

The username may be stored in the profile without the password being in the file, at which point the authorization will (of course) fail if the password is not provided on the command line via -pw during invocation.

### OAuth
Before Centrify CLI can use OAuth against the service, the service must be configured.  See [[Configuring Centrify Service OAuth for Centirfy CLI]].

OAuth allows authenticating a token that will time out eventually (five hours is the default, configured in the Web App settings page of the management portal), but can be used without additional authentication until then... and does not require an account password after that.

To get a token, use the "requestToken" command (with appropriate credentials).  Note that the token is quite long; over 600 characters.  So it may not always be practical to pass it using the `-token` command line option.  Instead, you can pass it once with `-token _token_ saveToken`, and it will be used in future communications.  (The token can also be stored for a specific profile.)

Warning: If/when the token expires, it is still the default authentication mechanism for the profile or configuration.  Pass an empty value to clear it.)

Centrify CLI accepts either the entire URI string or the token itself.  Because the URI string has command-line reserved characters (particularly & (ampersand)), it _**must**_ be enclosed in quotes (') when on the command line.

Example: `ccli -token "https://myco.my.centrify.com/sysinfo/dummy?state=Y2LL3XV5scOlfFN&access_token=eyJhbGciOiJSU..."`

### User/Password Authentication
The alternative to OAuth is to specify the user name and password, using -u and -pw.  These can be stored in the configuration or in a profile, such that they need not be provided each time.  Note that users that require MFA cannot authenticate via this method.  Also note the password will not be saved to config by default; you must provide the `-savepw` option to do so (not recommended) which will save the password in clear text.

## Profiles
Profiles hold server connection parameters.  _The typical user will not need profiles, as the centrifycli.config file contains a default profile_.  These are for users switching between multiple Centrify tenants or users regularly.

### Creating a Profile
Create a profile by setting the appropriate configuration via command line args and use 'saveprofile'.

`OAuth version:`
  `ccli saveprofile -p MyProfile -url https://myco.my.centrify.com -u myuser@myco.com -app MyCliApp`
  `ccli requesttoken -p MyProfile`

`User version:`
  `ccli saveprofile -p MyProfile -url https://myco.my.centrify.com -u myuser@myco.com`

### List Existing Profiles
Use the 'listporfiles' command: `ccli listprofiles`

### Use a Profile for a REST command
Provide profile command line arg with the name of the Profile: `ccli /UserMgmt/GetUserAttributes -ja ID="cdsuser1@myco.com" -p MyProfile`

# Examples

## List API Endpoints relating to "secrets"
`ccli findapi secret`

## Configure ccli to connect to a server by default:

### Example before configuring:
`ccli /ServerManage/GetSecretsAndFolders -j "{'Parent': ''}"`

Response:
`Could not find config file C:\Users\cliuser\centrifycli.config
Exception: Exception: Invalid URI: The format of the URI could not be determined.'

### Running with command-line authentication:
`ccli /ServerManage/GetSecretsAndFolders -j "{'Parent': ''}" -user admin@myco.com -pw supersecretpwd -url https://myco.my.centrify.com`

### Saving Authentication to the default configuration
`ccli saveConfig -user admin@myco.com -url https://myco.my.centrify.com`

Running with the configured (_non-explicit_) authentication
This time it picks it up from the configuration file at ${UserHome}/centrifycli.config

`ccli /ServerManage/GetSecretsAndFolders -pw supersecretpwd -j "{'Parent': '' }"

	{
	  "IsAggregate": false,
	  "Count": 1,
	  "Columns": [
	  ...
	}`

### Command with no parameters
`ccli /sysinfo/version`

### Examples of optional and parameter passing
`ccli /UserMgmt/GetUserAttributes`

`ccli /UserMgmt/GetUserAttributes -j "{ 'ID': 'cdsuser1@myco.com' }"`

`ccli /UserMgmt/GetUserAttributes -ja ID="cdsuser1@myco.com"`
