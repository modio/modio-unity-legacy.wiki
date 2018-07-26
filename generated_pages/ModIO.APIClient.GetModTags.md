# [APIClient](ModIO.APIClient).GetModTags

public static void GetModTags(int modId, [RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModTag](ModIO.ModTag)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all tags for the corresponding mod. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTag]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

