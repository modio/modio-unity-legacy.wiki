# [APIClient](ModIO.APIClient).AddMod

public static void AddMod([AddModParameters](ModIO.API.AddModParameters) parameters, Action\<[ModProfile](ModIO.ModProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters | The values to be uploaded with to the new mod profile |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits a new mod profile to the mod.io servers.

The new mod profile is created as a mod belonging to the game id stored in [[ModIO.APIClient.gameId]]. Successful requests will return the newly created [ModProfile](ModIO.ModProfile).

By default new mods are [NotAccepted](ModIO.ModStatus.NotAccepted) and [Public](ModIO.ModVisibility.Public). They can only be [accepted](ModIO.ModStatus.Accepted) and made available via the API once a [Modfile](ModIO.Modfile) has been uploaded. Media, Metadata Key Value Pairs and Dependencies can also be added after a mod profile is created.

See also: [docs.mod.io page](https://docs.mod.io/#add-mod)

