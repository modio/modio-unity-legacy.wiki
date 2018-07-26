# [APIClient](ModIO.APIClient).GetUserGames

public static void GetUserGames(Action\<[ResponseArray](ModIO.API.ResponseArray)\<[GameProfile](ModIO.GameProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback |  |
| errorCallback |  |

## Description

Get all games the authenticated user added or is a team member of. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

