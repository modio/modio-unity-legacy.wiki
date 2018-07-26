# [APIClient](ModIO.APIClient).GetAllMods

public static void GetAllMods([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModProfile](ModIO.ModProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all mods for the corresponding game. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

