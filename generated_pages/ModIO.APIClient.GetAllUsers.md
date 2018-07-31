# [APIClient](ModIO.APIClient).GetAllUsers

public static void GetAllUsers([RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[UserProfile](ModIO.UserProfile)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all the user profiles on mod.io.

A successful request will return a [ResponseArray](ModIO.API.ResponseArray) of [UserProfiles](ModIO.UserProfile) that match the filtering and pagination parameters supplied.

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

