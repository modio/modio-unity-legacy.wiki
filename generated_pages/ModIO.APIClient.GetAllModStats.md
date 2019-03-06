# [APIClient](ModIO.APIClient).GetAllModStats

public static void GetAllModStats([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModStatistics](ModIO.ModStatistics)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the statistics for all mods.

[docs.mod.io page](https://docs.mod.io/#get-all-mod-stats)

Gets all mod stats for mods of the game/app. Successful request will return a [RequestPage](ModIO.API.RequestPage) of [ModStatistics](ModIO.ModStatistics).

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [[ModIO.API.GetAllModStatsFilterFields]]

