# [APIClient](ModIO.APIClient).GetGame

public static void GetGame(Action\<[GameProfile](ModIO.GameProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the game's/app's profile from the mod.io servers.

A successful request will return the [GameProfile](ModIO.GameProfile) matching the id stored in [[ModIO.APIClient.gameId]].

See also: [docs.mod.io page](https://docs.mod.io/#get-game)

