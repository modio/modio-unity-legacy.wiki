# [APIClient](ModIO.APIClient).GetMod

public static void GetMod(int modId, Action\<[ModProfile](ModIO.ModProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | The id of the mod profile to retrieve |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the [[ModIO.ModProfile]] for the mod with the given id.

