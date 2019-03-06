# [APIClient](ModIO.APIClient).AddModTeamMember

public static void AddModTeamMember(int modId, [AddModTeamMemberParameters](ModIO.API.AddModTeamMemberParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to add the team member to |
| parameters | The values to be uploaded with to the new mod profile |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits a new team member to a mod.

Calling this function submits the data to the mod.io servers and if successful, will generate a [ModTeamChanged](ModIO.ModEventType.ModTeamChanged)[ModEvent](ModIO.ModEvent).

See also: [docs.mod.io page](https://docs.mod.io/#add-mod-team-member), [ModIO.ModEvent]

