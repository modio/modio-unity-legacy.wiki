# [APIClient](ModIO.APIClient).GetAllModEvents

public static void GetAllModEvents([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action[[ResponseArray](ModIO.API.ResponseArray)[[ModEvent](ModIO.ModEvent)]] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |
## Description

Get all mods events for the corresponding game sorted by latest event first. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModEvent]]. 



