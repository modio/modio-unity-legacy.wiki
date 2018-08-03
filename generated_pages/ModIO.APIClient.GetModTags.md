# [APIClient](ModIO.APIClient).GetModTags

public static void GetModTags(int modId, [RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModTag](ModIO.ModTag)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to fetch tags for |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the tags applied to the given mod.

This is a filterable endpoint that returns all of the tags matching the filter and pagination parameters. A successful request will return a [ResponseArray](ModIO.API.ResponseArray) of the [ModTags](ModIO.ModTag) applied to the given mod.

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

