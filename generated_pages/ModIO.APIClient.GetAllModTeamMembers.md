# [APIClient](ModIO.APIClient).GetAllModTeamMembers

public static void GetAllModTeamMembers(int modId, [RequestFilter](ModIO.RequestFilter) filter, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[ModTeamMember](ModIO.ModTeamMember)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to get team members for |
| filter | The filter parameters to be applied to the request |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the team members for a mod.

Any users that are listed as team members for the given mod will be retrieved. A successful request will return a [RequestPage](ModIO.RequestPage) of [ModTeamMembers](ModIO.ModTeamMember).

See the [mod.io filtering documentation](https://docs.mod.io/#filtering) for more comprehensive explanation of the filtering and pagination parameters.

See also: [docs.mod.io page](https://docs.mod.io/#get-all-mod-team-members), [[ModIO.API.GetAllModTeamMembersFilterFields]]

