# [APIClient](ModIO.APIClient).EditMod

public static void EditMod(int modId, [EditModParameters](ModIO.API.EditModParameters) parameters, Action\<[ModProfile](ModIO.ModProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Id of the mod profile to update |
| parameters | Altered values to submit in the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits changes to an existing mod profile.

This function is only able to update the parameters found in the [EditModParameters](ModIO.API.EditModParameters) class. To update the logo or media associated with a mod, use [[ModIO.APIClient.AddModMedia]]. The same applies to Modfiles, Metadata Key Value Pairs and Dependencies which are all managed via other endpoints. A successful request will return the updated [ModProfile](ModIO.ModProfile).

See also: [docs.mod.io page](https://docs.mod.io/#edit-mod)

