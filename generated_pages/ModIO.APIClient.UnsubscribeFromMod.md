# [APIClient](ModIO.APIClient).UnsubscribeFromMod

public static void UnsubscribeFromMod(int modId, Action successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to be unsubscribed from |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Unsubscribes the authenticated user from a mod.

A successful request will return a confirmation [APIMessage](ModIO.APIMessage) with the code 204 No Content. As users can unsubscribe from mods via the mod.io web interface it is recommended that any cached records are updated via [[ModIO.APIClient.GetUserEvents]].

See also: [docs.mod.io page](https://docs.mod.io/#unsubscribe-from-mod) [[ModIO.UserAuthenticationData.token]], [[ModIO.APIClient.SubscribeToMod]]

