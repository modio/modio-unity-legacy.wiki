# [APIClient](ModIO.APIClient).GetAllModEvents

public static void GetAllModEvents([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModEvent](ModIO.ModEvent)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all the mod update events for the game profile

Successful request will return a [ResponseArray](ModIO.API.ResponseArray) of [ModEvents](ModIO.ModEvent).

It is recommended that games and apps poll this endpoint as a method of ensuring cached data is current. Consider caching the timestamp for the last request sent via this endpoint to allow its application in this filter parameter in future calls, return only unacquired updates.

See also: [[ModIO.API.GetModEventsFilterFields]]

