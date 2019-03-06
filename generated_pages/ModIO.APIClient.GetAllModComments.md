# [APIClient](ModIO.APIClient).GetAllModComments

public static void GetAllModComments(int modId, [RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModComment](ModIO.ModComment)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to fetch comments for |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all the comments for a mod.

Get all comments posted in the mods profile. Successful request will return a [RequestPage](ModIO.RequestPage) of [Comment Objects](ModIO.ModComment).

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-all-mod-comments), [[ModIO.API.GetAllModCommentsFilterFields]]

