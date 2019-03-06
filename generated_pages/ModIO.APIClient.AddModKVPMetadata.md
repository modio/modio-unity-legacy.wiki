# [APIClient](ModIO.APIClient).AddModKVPMetadata

public static void AddModKVPMetadata(int modId, [AddModKVPMetadataParameters](ModIO.API.AddModKVPMetadataParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to submit tags from |
| parameters | KVP data to add to the mod |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submit KVP Metadata to a mod.

A successful request will return a confirmation [APIMessage](ModIO.APIMessage). It is recommended that the mod upload tool developed defines and submits metadata behind the scenes, to avoid incorrect values affecting gameplay.

See also: [docs.mod.io page](https://docs.mod.io/#add-all-mod-kvp-metadata)

