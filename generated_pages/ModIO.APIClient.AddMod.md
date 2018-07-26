# [APIClient](ModIO.APIClient).AddMod

public static void AddMod([AddModParameters](ModIO.API.AddModParameters) parameters, Action\<[ModProfile](ModIO.ModProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Add a mod. Successful request will return the newly created [[ModIO.ModProfile]]. By publishing your mod on mod.io, you are agreeing to the mod.io distribution agreement.

By default new mods are [[ModIO.ModStatus.NotAccepted]] and [[ModIO.ModVisibility.Public]]. They can only be [[ModIO.ModStatus.Accepted]] and made available via the API once a [[ModIO.Modfile]] has been uploaded. Media, Metadata Key Value Pairs and Dependencies can also be added after a mod profile is created.

