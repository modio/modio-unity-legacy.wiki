# [APIClient](ModIO.APIClient).GetAllGames

public static void GetAllGames([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[GameProfile](ModIO.GameProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all games. Successful request will return an [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

