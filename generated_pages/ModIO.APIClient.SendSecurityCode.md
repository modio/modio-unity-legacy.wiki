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

This request is the first step of authenticating a user account for the game/app, requesting that the mod.io servers send a security code to the provided email address as a means of authenticating the user account.

See [Authentication and Security](Authentication-And-Security#game-profile-api-key-and-id) for more information.

See also: [docs.mod.io page](https://docs.mod.io/#authentication), [[ModIO.APIClient.GetOAuthToken]], [[ModIO.UserAuthenticationData]]

