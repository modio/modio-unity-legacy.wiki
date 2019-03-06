# [APIClient](ModIO.APIClient).GetUser

public static void GetUser(int userId, Action\<[UserProfile](ModIO.UserProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| userId | Id of the user profile to retrieve |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches a user profile from the mod.io servers.

A successful request will return the [UserProfile](ModIO.UserProfile) that matches the given id.

See also: [docs.mod.io page](https://docs.mod.io/#get-user)

