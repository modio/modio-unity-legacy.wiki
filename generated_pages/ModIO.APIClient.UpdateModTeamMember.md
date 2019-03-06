# [APIClient](ModIO.APIClient).UpdateModTeamMember

public static void UpdateModTeamMember(int modId, int teamMemberId, [UpdateModTeamMemberParameters](ModIO.API.UpdateModTeamMemberParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod the team member belongs to |
| teamMemberId | Team member to be updated |
| parameters | The values to be updated in the team member profile |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits changes to a mod team member.

Calling this function submits updates to the mod.io servers for the given team member id and if successful returns a confirmation [APIMessage](ModIO.APIMessage).

See also: [docs.mod.io page](https://docs.mod.io/#update-mod-team-member)

