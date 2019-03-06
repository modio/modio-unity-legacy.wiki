# [APIClient](ModIO.APIClient).GetAllModDependencies

public static void GetAllModDependencies(int modId, [RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModDependency](ModIO.ModDependency)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to fetch dependencies for |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all the dependencies for a mod.

**NOTE:** Because of the complexity of supporting nested dependencies, we recommend you treat dependencies as a recommendation for your players, and do not process dependencies automatically when installing a mod unless absolutely required. Successful request will return a [RequestPage](ModIO.RequestPage) of [Mod Dependencies Objects](ModIO.ModDependency).

See also: [docs.mod.io page](https://docs.mod.io/#get-all-mod-dependencies), [[ModIO.API.GetAllModDependenciesFilterFields]]

