# [APIClient](ModIO.APIClient).AddGameTagOption

public static void AddGameTagOption([AddGameTagOptionParameters](ModIO.API.AddGameTagOptionParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | The mod tags and categories to add |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Adds mod tag categories to the game profile.

A successful request will return an (APIMessage)[ModIO.APIMessage].

**NOTE:** You can also modify the mod tags available via the mod.io web interface. This is the recommended approach.

See also: [[ModIO.APIClient.gameId]]

