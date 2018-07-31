# [APIClient](ModIO.APIClient).GetOAuthToken

public static void GetOAuthToken(string securityCode, Action\<string> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| securityCode | Security code sent to the user's email address |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Requests a user OAuthToken in exchange for a security code.

This request is the second step of authenticating a user account for the game/app.

See [Authentication and Security](Authentication-And-Security#game-profile-api-key-and-id) for more information, and the [mod.io docs](https://docs.mod.io/#authentication) for an in-depth explanation of the authentication process.

See also: [[ModIO.APIClient.SendSecurityCode]]

