# [APIClient](ModIO.APIClient).EditModfile

public static void EditModfile(int modId, int modfileId, [EditModfileParameters](ModIO.API.EditModfileParameters) parameters, Action\<[Modfile](ModIO.Modfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod that the modfile belongs to |
| modfileId | Modfile that will receive the updated values |
| parameters | The values to be updated |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits changes to an existing modfile.

This function is only able to update the parameters found in the [EditModfileParameters](ModIO.API.EditModfileParameters) class. To update a binary, submitting a new modfile is necessary. A successful request will return the updated [Modfile](ModIO.Modfile).

See also: [docs.mod.io page](https://docs.mod.io/#edit-modfile)

