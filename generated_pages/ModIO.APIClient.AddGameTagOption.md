# [APIClient](ModIO.APIClient).AddGameTagOption

public static void AddGameTagOption([AddGameTagOptionParameters](ModIO.API.AddGameTagOptionParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | The mod tags and categories to add |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits new mod tag categories to the mod.io servers.

A successful request will return a confirmation [APIMessage](ModIO.APIMessage).

**NOTE:** You can also modify the mod tags available via the mod.io web interface. This is the recommended approach.

See also: [docs.mod.io page](https://docs.mod.io/#add-game-tag-option), [[ModIO.APIClient.gameId]]

