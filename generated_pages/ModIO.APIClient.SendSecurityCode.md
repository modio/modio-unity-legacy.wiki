# [APIClient](ModIO.APIClient).SendSecurityCode

public static void SendSecurityCode(string emailAddress, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| emailAddress | Email address for a new or existing account |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Requests a login code be sent to an email address.

This request is the first step of authenticating a user account for the game/app.

See [Authentication and Security](Authentication-And-Security#game-profile-api-key-and-id) for more information, and the [mod.io docs](https://docs.mod.io/#authentication) for an in-depth explanation of the authentication process.

See also: [[ModIO.APIClient.GetOAuthToken]]

