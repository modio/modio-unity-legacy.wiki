# [APIClient](ModIO.APIClient).GetAllUsers

public static void GetAllUsers([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[UserProfile](ModIO.UserProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all users registered on mod.io. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.UserProfile]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

