# [APIClient](ModIO.APIClient).GetUserGames

public static void GetUserGames(Action\<[RequestPage](ModIO.RequestPage)\<[GameProfile](ModIO.GameProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the games that the authenticated user is a team member of.

A successful request returns a [RequestPage](ModIO.RequestPage) of all the [GameProfiles](ModIO.GameProfile) that the authenticated user added to the mod.io servers or is a team member of.

See also: [docs.mod.io page](https://docs.mod.io/#get-user-games), [[ModIO.UserAuthenticationData]]

