# [APIClient](ModIO.APIClient).AddGameMedia

public static void AddGameMedia([AddGameMediaParameters](ModIO.API.AddGameMediaParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | The game media to be added |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Upload new media to the game profile on the mod.io servers.

The profile returned will be the one with the id stored in [[ModIO.APIClient.gameId]]. A successful request will return an [APIMessage](ModIO.APIMessage).

**NOTE:** You can also edit game media directly via the mod.io web interface. This is the recommended approach.

