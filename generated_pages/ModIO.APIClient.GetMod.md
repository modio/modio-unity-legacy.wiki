# [APIClient](ModIO.APIClient).GetMod

public static void GetMod(int modId, Action\<[ModProfile](ModIO.ModProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | The id of the mod profile to retrieve |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches a mod profile from the mod.io servers.

See also: [docs.mod.io page](https://docs.mod.io/#get-all-mods)

