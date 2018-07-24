# [APIClient](ModIO.APIClient).DeleteModTeamMember

public void DeleteModTeamMember;

## Description

Delete a user from a mod team. This will revoke their access rights if they are not the original creator of the resource. Successful request will return 204 No Content and fire a [[ModIO.ModEventType.ModTeamChanged]] [[ModIO.ModEvent]]. 



