# [APIClient](ModIO.APIClient).EditGame

public static void EditGame([EditGameParameters](ModIO.API.EditGameParameters) parameters, Action\<[GameProfile](ModIO.GameProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | The updated values for the game profile |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Update the game profile for the game id stored in [[ModIO.APIClient.gameId]].

This function only supports the game profile fields listed in the [[ModIO.API.EditGameParameters]] class. To update the icon, logo or header fields use [[ModIO.APIClient.AddGameMedia]]. A successful request will return updated [[ModIO.GameProfile]].

**NOTE:** You can also edit a game profile directly using the on the mod.io web interface. This is the recommended approach.

