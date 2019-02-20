# [APIClient](ModIO.APIClient).GetUserEvents

public static void GetUserEvents([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[UserEvent](ModIO.UserEvent)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Fetch the update events for the authenticated user.

