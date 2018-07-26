# [APIClient](ModIO.APIClient).AddModTeamMember

public static void AddModTeamMember(int modId, [AddModTeamMemberParameters](ModIO.API.AddModTeamMemberParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Add a user to a mod team. Successful request will return an [[ModIO.APIMessage]] and fire a [[ModIO.ModEventType.ModTeamChanged]] [[ModIO.ModEvent]].

