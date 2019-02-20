# [APIClient](ModIO.APIClient).GetUserModfiles

public static void GetUserModfiles([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[Modfile](ModIO.Modfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Fetches the modfiles that the authenticated user uploaded.

