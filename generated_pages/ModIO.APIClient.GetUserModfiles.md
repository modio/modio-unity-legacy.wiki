# [APIClient](ModIO.APIClient).GetUserModfiles

public static void GetUserModfiles([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[Modfile](ModIO.Modfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter to be applied to the request |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all modfiles the authenticated user uploaded. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.Modfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

