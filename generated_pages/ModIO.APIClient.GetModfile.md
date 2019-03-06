# [APIClient](ModIO.APIClient).GetModfile

public static void GetModfile(int modId, int modfileId, Action\<[Modfile](ModIO.Modfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Id of the mod for the request modfile |
| modfileId | Id of the requested modfile |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetch the a modfile from the mod.io servers.

Successful request will return a single [Modfile](ModIO.Modfile) matching the given mod and modfile ids.

**NOTE:** If the game requires mod downloads to be initiated via the API, the [download url](ModIO.ModfileLocator.binaryURL) contained in the [download locator](ModIO.Modfile.downloadLocator) will expire at the time indicated by the value of Modfile.downloadLocator.dateExpires and is thus unwise to cache.

See also: [docs.mod.io page](https://docs.mod.io/#get-modfile)

