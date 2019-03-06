# [APIClient](ModIO.APIClient).GetUserRatings

public static void GetUserRatings([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModRating](ModIO.ModRating)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all the ratings submitted by the authenticated user.

[docs.mod.io page](https://docs.mod.io/#get-user-ratings)

Gets all mod ratings submitted by the authenticated user. Successful request will return a [RequestPage](ModIO.RequestPage) of [Rating Objects](ModIO.ModRating).

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-user-modfiles), [[ModIO.API.GetUserRatingsFilterFields]], [[ModIO.UserAuthenticationData]]

