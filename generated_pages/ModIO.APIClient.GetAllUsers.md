# [APIClient](ModIO.APIClient).GetAllUsers

public static void GetAllUsers([RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[UserProfile](ModIO.UserProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all the user profiles on mod.io.

A successful request will return a [RequestPage](ModIO.RequestPage) of [UserProfiles](ModIO.UserProfile) that match the filtering and pagination parameters supplied.

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-all-users), [[ModIO.API.GetAllUsersFilterFields]]

