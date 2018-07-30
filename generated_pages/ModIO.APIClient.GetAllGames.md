# [APIClient](ModIO.APIClient).GetAllGames

public static void GetAllGames([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[GameProfile](ModIO.GameProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all games profiles from the mod.io servers matching the filter and pagination parameters.

Successful requests return an [[ModIO.API.ResponseArray]] of [[ModIO.GameProfile]].

See the [mod.io filtering documentation ](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

