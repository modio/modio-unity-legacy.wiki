# [APIClient](ModIO.APIClient).EditGame

public static void EditGame([EditGameParameters](ModIO.API.EditGameParameters) parameters, Action\<[GameProfile](ModIO.GameProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Update details for a game. If you want to update the icon, logo or header fields you need to use the [[ModIO.APIClient.AddGameMedia]] endpoint. Successful request will return updated [[ModIO.GameProfile]].

You can also edit your games profile on the mod.io website. This is the recommended approach.

