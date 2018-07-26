# [APIClient](ModIO.APIClient).UnsubscribeFromMod

public static void UnsubscribeFromMod(int modId, Action successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| successCallback |  |
| errorCallback |  |

## Description

Unsubscribe the authenticated user from the corresponding mod. No body parameters are required for this action. Successful request will return 204 No Content.

Users can unsubscribe from mods via the mod.io web interface. Thus we recommend you poll [[ModIO.APIClient.GetUserEvents]] to keep a user's mods collection up to date.

