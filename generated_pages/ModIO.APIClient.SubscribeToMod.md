# [APIClient](ModIO.APIClient).SubscribeToMod

public static void SubscribeToMod(int modId, Action\<[ModProfile](ModIO.ModProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to be subscribed to |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Subscribes the authenticated user to a mod.

A successful request will return the [ModProfile](ModIO.ModProfile) of the newly subscribed mod. As users can subscribe to mods via the mod.io web interface it is recommended that any cached records are updated via [[ModIO.APIClient.GetUserEvents]].

See also: [docs.mod.io page](https://docs.mod.io/#subscribe-to-mod) [[ModIO.UserAuthenticationData.token]], [[ModIO.APIClient.UnsubscribeFromMod]]

