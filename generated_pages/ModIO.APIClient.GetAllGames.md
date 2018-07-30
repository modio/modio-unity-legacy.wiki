# [APIClient](ModIO.APIClient).GetAllGames

public static void GetAllGames([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[GameProfile](ModIO.GameProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter |  |
| pagination |  |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetchs all games profiles from the mod.io servers matching the filter and pagination parameters.

Successful request will return an [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]]. We recommended reading the [filtering documentation](https://docs.mod.io/#filtering) to return only the records you want.

