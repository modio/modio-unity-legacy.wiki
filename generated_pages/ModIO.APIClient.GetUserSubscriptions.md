# [APIClient](ModIO.APIClient).GetUserSubscriptions

public static void GetUserSubscriptions([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModProfile](ModIO.ModProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all mod's the authenticated user is subscribed to. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

