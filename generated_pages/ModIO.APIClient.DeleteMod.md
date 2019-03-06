# [APIClient](ModIO.APIClient).DeleteMod

public static void DeleteMod(int modId, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Id of the mod to be deleted |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Deletes a mod profile from the mod.io servers.

Sets the status of a mod profile to [Deleted](ModIO.ModStatus.Deleted). This will close the mod profile meaning it cannot be viewed or retrieved via API requests but will still exist on the servers, allowing it to be restored at a later date. A successful request will generate a [ModUnavailable](ModIO.ModEventType.ModUnavailable)[ModEvent](ModIO.ModEvent), and return a confirmation [APIMessage](ModIO.APIMessage) with the code 204 No Content.

**NOTE:** A mod may be permanently removed from the mod.io servers via the website interface.

See also: [docs.mod.io page](https://docs.mod.io/#delete-mod)

