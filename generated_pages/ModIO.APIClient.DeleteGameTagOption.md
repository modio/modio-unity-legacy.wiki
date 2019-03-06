# [APIClient](ModIO.APIClient).DeleteGameTagOption

public static void DeleteGameTagOption([DeleteGameTagOptionParameters](ModIO.API.DeleteGameTagOptionParameters) parameters, Action successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | The mod tags and categories to remove |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Removes mod tag options from the mod.io servers.

This function can delete individual tags or entire categories.

**NOTE:** You can also modify the mod tags available via the mod.io web interface. This is the recommended approach.

See also: [docs.mod.io page](https://docs.mod.io/#delete-game-tag-option), [[ModIO.APIClient.gameId]]

