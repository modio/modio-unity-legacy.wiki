# [APIClient](ModIO.APIClient).AddModKVPMetadata

public static void AddModKVPMetadata(int modId, [AddModKVPMetadataParameters](ModIO.API.AddModKVPMetadataParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Add metadata for this mod as searchable key value pairs. Metadata is useful to define how a mod works, or other information you need to display and manage the mod. Successful request will return an [[ModIO.APIMessage]].

A mod might change gravity and the rate of fire of weapons, you could define these properties as key value pairs. 

We recommend the mod upload tool you create defines and submits metadata behind the scenes, because if these settings affect gameplay, invalid information may cause problems.

