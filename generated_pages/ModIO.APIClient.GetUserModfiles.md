# [APIClient](ModIO.APIClient).GetUserModfiles

public static void GetUserModfiles([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[Modfile](ModIO.Modfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the modfiles that the authenticated user uploaded.

A successful request returns a [RequestPage](ModIO.RequestPage) of all the [Modfiles](ModIO.Modfile) that the authenticated user uploaded to the mod.io servers, and matches the filter and pagination parameters.

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-user-modfiles), [[ModIO.API.GetUserModfilesFilterFields]], [[ModIO.UserAuthenticationData]]

