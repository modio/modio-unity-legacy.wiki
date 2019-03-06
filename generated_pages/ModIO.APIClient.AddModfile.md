# [APIClient](ModIO.APIClient).AddModfile

public static void AddModfile(int modId, [AddModfileParameters](ModIO.API.AddModfileParameters) parameters, Action\<[Modfile](ModIO.Modfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Destination mod for the new modfile |
| parameters | The values to be uploaded with to the new modfile |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits a new modfile and binary to the mod.io servers.

Successful requests will return the newly created [Modfile](ModIO.Modfile). It is recommended that an upload tool check mods are stable and free from any critical issues.

See also: [docs.mod.io page](https://docs.mod.io/#add-modfile)

