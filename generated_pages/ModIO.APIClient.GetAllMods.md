# [APIClient](ModIO.APIClient).GetAllMods

public static void GetAllMods([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModProfile](ModIO.ModProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all mod profiles from the mod.io servers.

A successful request returns a [RequestPage](ModIO.RequestPage) of [ModProfiles](ModIO.ModProfile) that match the filtering and pagination parameters supplied.

**NOTE:** As with all requests send via [APIClient](ModIO.APIClient), the results of this query are limited to mods belonging to the game matching [[ModIO.APIClient.gameId]].

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-all-mods), [[ModIO.API.GetAllModsFilterFields]]

