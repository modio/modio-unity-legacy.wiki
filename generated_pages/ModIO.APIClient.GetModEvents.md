# [APIClient](ModIO.APIClient).GetModEvents

public static void GetModEvents(int modId, [RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModEvent](ModIO.ModEvent)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get the event log for a mod, showing changes made sorted by latest event first. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModEvent]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

