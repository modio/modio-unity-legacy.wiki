# [APIClient](ModIO.APIClient).GetAllMods

public static void GetAllMods([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModProfile](ModIO.ModProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all mods for the game id stored in [[ModIO.APIClient.gameId]] matching the filtering and pagination parameters supplied.

Successful request will the results of the query as a [[ModIO.API.ResponseArray]] of [[ModIO.ModProfile]]

See the [mod.io filtering documentation ](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

