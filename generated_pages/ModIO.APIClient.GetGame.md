# [APIClient](ModIO.APIClient).GetGame

public static void GetGame(Action\<[GameProfile](ModIO.GameProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Gets the game profile matching the value stored in [[ModIO.APIClient.gameId]].

Successful request will return a single [[ModIO.GameProfile]].

