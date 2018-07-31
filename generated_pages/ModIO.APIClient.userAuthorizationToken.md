# [APIClient](ModIO.APIClient).userAuthorizationToken

public static string userAuthorizationToken;

## Description

User OAuthToken that the APIClient submits in requests.

This value uniquely identifies the user and their access rights for a specific game or app, and allows the authentication of the user's credentials in update/submission requests to the mod.io servers and query the authenticated user's details.

See [Authentication and Security](Authentication-And-Security#user-authentication) for more information.

See also: [[ModIO.APIClient.SendSecurityCode]], [[ModIO.APIClient.GetOAuthToken]]

## Initialized Value

```c#
null
```

