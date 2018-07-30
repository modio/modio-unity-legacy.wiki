# [APIClient](ModIO.APIClient).GetAllGameTagOptions

public static void GetAllGameTagOptions(Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModTagCategory](ModIO.ModTagCategory)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the tag categories specified by the game profile.

The response will be a [ResponseArray](ModIO.API.ResponseArray) of [ModTagCategories](ModIO.ModTagCategory) that define the tagging options for the mod profiles belonging to the game matching the id stored in [[ModIO.APIClient.gameId]].

See also: [[ModIO.APIClient.gameId]]

