# [APIClient](ModIO.APIClient).AddModKVPMetadata

public static void AddModKVPMetadata(int modId, [AddModKVPMetadataParameters](ModIO.API.AddModKVPMetadataParameters) parameters, Action[[APIMessage](ModIO.APIMessage)] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |
## Description

Add metadata for this mod as searchable key value pairs. Metadata is useful to define how a mod works, or other information you need to display and manage the mod. Successful request will return an [[ModIO.APIMessage]]. 



