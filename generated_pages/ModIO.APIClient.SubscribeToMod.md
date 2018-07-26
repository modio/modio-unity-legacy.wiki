# [APIClient](ModIO.APIClient).SubscribeToMod

public static void SubscribeToMod(int modId, Action\<[ModProfile](ModIO.ModProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| successCallback |  |
| errorCallback |  |

## Description

Subscribe the authenticated user to a corresponding mod. No body parameters are required for this action. Successful request will return the [[ModIO.ModProfile]] of the newly subscribed mod.

Users can subscribe to mods via the mod.io web interface. Thus we recommend you poll [[ModIO.APIClient.GetUserEvents]] to keep a user's mods collection up to date.

