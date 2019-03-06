# [APIClient](ModIO.APIClient).DeleteModTeamMember

public static void DeleteModTeamMember(int modId, int teamMemberId, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod the team member belongs to |
| teamMemberId | Team member to be deleted |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits a delete request for a mod team member.

A successful request will revoke a user's access rights to the mod, generate a [ModTeamChanged](ModIO.ModEventType.ModTeamChanged)[ModEvent](ModIO.ModEvent), and return an [APIMessage](ModIO.APIMessage) with the code: 204 No Content.

See also: [docs.mod.io page](https://docs.mod.io/#delete-mod-team-member)

