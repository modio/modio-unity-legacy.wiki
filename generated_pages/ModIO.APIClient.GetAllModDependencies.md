# [APIClient](ModIO.APIClient).GetAllModDependencies

public static void GetAllModDependencies(int modId, [RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModDependency](ModIO.ModDependency)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Fetches all the dependencies for a mod.

