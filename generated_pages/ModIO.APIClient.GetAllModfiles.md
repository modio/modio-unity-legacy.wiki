# [APIClient](ModIO.APIClient).GetAllModfiles

public static void GetAllModfiles(int modId, [RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action[[ResponseArray](ModIO.API.ResponseArray)[[Modfile](ModIO.Modfile)]] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |
## Description

Get all files that are published for the corresponding mod. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.Modfile]]. We recommended reading the [filtering documentation ](https://docs.mod.io/#filtering) to return only the records you want. 



