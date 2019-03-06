# [APIClient](ModIO.APIClient).AddModDependencies

public static void AddModDependencies(int modId, [AddModDependenciesParameters](ModIO.API.AddModDependenciesParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to add dependencies to |
| parameters | Dependency data to add |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits new dependencides for a mod.

