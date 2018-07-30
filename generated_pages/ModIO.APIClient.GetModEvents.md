# [APIClient](ModIO.APIClient).GetModEvents

public static void GetModEvents(int modId, [RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModEvent](ModIO.ModEvent)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to fetch events for |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the update events for a given mod.

A successful request will return a [ResponseArray](ModIO.API.ResponseArray) of [ModEvents](ModIO.ModEvent).

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

