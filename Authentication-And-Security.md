The mod.io API uses to forms of authentication:
* An API Key for unauthenticated users that is unique to a game profile.
* An OAuthToken for authenticated users that is unique to a user on a per profile basis.
This topic is covered in detail in the [mod.io API documentation](https://docs.mod.io/#authentication), and it is recommended reading for a better understanding of the authentication process. It is briefly covered below as to how it pertains to mod.io UNITY.

## Game Profile API Key and ID

The Game Profile API Key allows `GET` requests to to be sent to the API for the purpose of browsing and downloading mod profiles. Requests sent using an API Key are currently not limited in number (see: [Rate Limiting](https://docs.mod.io/#rate-limiting)) but offer only a very restricted set of privileges, and thus we recommend that most apps encourage players to sign-in to allow a better understanding of their player-base, and facilitate community interaction.

Any API Key linked to a mod.io account or a Game Profile created with that account can be located at either of <https://mod.io/apikey/> or <https://test.mod.io/apikey/>, for the production and test servers respectively. This page also displays the Game Profile ID which needs to be included in the endpoint URL to successfully make calls to the API.

**NOTE:** _ALL_ Profiles (Game and User Accounts) are unique the environment in which they were created. Thus, the details and authentication credentials generated on the test server are in no way linked to those generated on the production server.  In effect, this means that an app that has been using one set of credentials in testing, will need those updated to reflect the production server values in order to function correctly on release.

[APIClient](ModIO.APIClient) is designed to be used in conjunction with a single game and thus requires the game credentials to be stored in the static variables `APIClient.gameId` and `APIClient.gameAPIKey` in order to correctly consume the API. [GlobalSettings](ModIO.GlobalSettings) provides a convenient location to store the Game Profile ID and Game Profile API Key, and the values stored in these variables are copied across during the static initialization of [APIClient](ModIO.APIClient).

## User Authentication

A valid OAuthToken submitted an API request allows the API to authenticate the user attempting the request, facilitating the use of `POST`, `PUT`, and `DELETE` methods; requests that involve uploading and updating data on the server such as uploading of mods, sending user ratings, and subscribing to mod profiles. Requesting this token is outlined in the 'Email Authentication Flow' under the [Authentication section in the mod.io API documentation](https://docs.mod.io/#authentication). In brief: the user supplies an email address (that may or may not belong to an existing user account), is sent an email containing a security code, and then inputs the code into the game or app to authenticate.

mod.io UNITY provides a native interface for this, in [APIClient](ModIO.APIClient):
* `APIClient.SendSecurityCode` requires an email address for the user attempting to log into the game or app, and will instruct the mod.io server to send a single-use security code to the provided email address.
* `APIClient.GetOAuthToken` requires a security code (the one the user has received via email via `APIClient.SendSecurityCode`), and responds to the query with the string representation of the OAuthToken mathcing the given security code.

[APIClient](ModIO.APIClient) requires a valid OAuthToken to be set under `APIClient.userAuthorizationToken` in order to succeed at requests requiring elevated privileges, and will assert this when compiled in `DEBUG` mode but not assert in a `RELEASE` build, expecting a `RELEASE` build to handle all forms of response that the API sends.  Furthermore, it is recommended that the game or app cache the OAuthToken provided by `APIClient.GetOAuthToken` such that a user doesn't need to undergo the login process upon restarting the game or app, and mod.io UNITY provides that functionality in `CacheClient.SaveAuthenticatedUserToken` and `CacheClient.LoadAuthenticatedUserToken`.
