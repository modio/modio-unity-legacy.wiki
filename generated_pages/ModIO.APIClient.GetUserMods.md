# [APIClient](ModIO.APIClient).GetUserMods

public static void GetUserMods([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModProfile](ModIO.ModProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the mods that the authenticated user is a team member of.

A successful request returns a [RequestPage](ModIO.RequestPage) of all the [ModProfiles](ModIO.ModProfile) that the authenticated user added to the mod.io servers or is a team member of, and matches the filter and pagination parameters.

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-user-mods), [[ModIO.API.GetUserModsFilterFields]], [[ModIO.UserAuthenticationData]]

