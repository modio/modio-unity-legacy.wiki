# [APIClient](ModIO.APIClient).GetAllModTeamMembers

public static void GetAllModTeamMembers(int modId, [RequestFilter](ModIO.RequestFilter) filter, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[ModTeamMember](ModIO.ModTeamMember)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| filter |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all users that are part of a mod team. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.ModTeamMember]]. We recommend reading the [filtering documentation ](https://docs.mod.io/#filtering) to return only the records you want.

