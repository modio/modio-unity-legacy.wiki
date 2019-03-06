# [APIClient](ModIO.APIClient).GetUserEvents

public static void GetUserEvents([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[UserEvent](ModIO.UserEvent)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetch the update events for the authenticated user.

A successful request returns a [RequestPage](ModIO.RequestPage) of [UserEvents](ModIO.UserEvent) that summarize the updates made to the authenticated user, and that match the filter and pagination parameters.

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-user-events), [[ModIO.API.GetUserEventsFilterFields]], [[ModIO.UserAuthenticationData]]

