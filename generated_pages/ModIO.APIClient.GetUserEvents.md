# [APIClient](ModIO.APIClient).GetUserEvents

public static void GetUserEvents([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[UserEvent](ModIO.UserEvent)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get events that have been fired specific to the user. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.UserEvent]]. We recommend reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

