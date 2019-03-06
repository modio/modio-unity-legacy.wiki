# [APIClient](ModIO.APIClient).DeleteModDependencies

public static void DeleteModDependencies(int modId, [DeleteModDependenciesParameters](ModIO.API.DeleteModDependenciesParameters) parameters, Action successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to remove dependencies from |
| parameters | Dependency data to remove |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Removes dependencides from a mod.

See also: [docs.mod.io page](https://docs.mod.io/#delete-mod-dependencies)

