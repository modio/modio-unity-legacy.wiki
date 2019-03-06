# [APIClient](ModIO.APIClient).GetAllGameTagOptions

public static void GetAllGameTagOptions(Action\<[RequestPage](ModIO.RequestPage)\<[ModTagCategory](ModIO.ModTagCategory)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the tag categories specified by the game profile.

The response will be a [RequestPage](ModIO.RequestPage) of [ModTagCategories](ModIO.ModTagCategory) that define the tagging options for the mod profiles belonging to the game matching the id stored in [[ModIO.APIClient.gameId]].

See also: [docs.mod.io page](https://docs.mod.io/#get-game-tag-options), [[ModIO.APIClient.gameId]]

