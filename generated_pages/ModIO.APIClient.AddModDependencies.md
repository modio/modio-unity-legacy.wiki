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

**NOTE:** Because of the complexity of supporting nested dependencies, we recommend you treat dependencies as a recommendation for your players, and do not process dependencies automatically when installing a mod unless absolutely required. Successful request will return an [APIMessage](ModIO.APIMessage).

See also: [docs.mod.io page](https://docs.mod.io/#add-mod-dependencies)

