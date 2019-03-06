# [APIClient](ModIO.APIClient).GetAuthenticatedUser

public static void GetAuthenticatedUser(Action\<[UserProfile](ModIO.UserProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the user profile for the authenticated user.

A successful request will return the [UserProfile](ModIO.UserProfile) that matches the token stored in [[ModIO.UserAuthenticationData.token]].

See also: [docs.mod.io page](https://docs.mod.io/#get-authenticated-user), [[ModIO.UserAuthenticationData]]

