# [APIClient](ModIO.APIClient).DeleteModKVPMetadata

public static void DeleteModKVPMetadata(int modId, [DeleteModKVPMetadataParameters](ModIO.API.DeleteModKVPMetadataParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to submit tags from |
| parameters | KVP data to remove from the mod |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Deletes KVP metadata from a mod.

Calling this function submits the delete request to the servers and if successful returns an [APIMessage](ModIO.APIMessage) with the code: 204 No Content.

See also: [docs.mod.io page](https://docs.mod.io/#delete-all-mod-kvp-metadata)

