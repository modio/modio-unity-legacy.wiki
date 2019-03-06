# [APIClient](ModIO.APIClient).AddGameMedia

public static void AddGameMedia([AddGameMediaParameters](ModIO.API.AddGameMediaParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | Game media to be added |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submit new game media to the mod.io servers.

The game profile that receives the media is the one matching [[ModIO.APIClient.gameId]]. A successful request will return a confirmation [APIMessage](ModIO.APIMessage).

**NOTE:** You can also edit game media directly via the mod.io web interface. This is the recommended approach.

See also: [docs.mod.io page](https://docs.mod.io/#add-game-media)

