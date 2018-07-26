# [APIClient](ModIO.APIClient).GetAllModKVPMetadata

public static void GetAllModKVPMetadata(int modId, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[MetadataKVP](ModIO.MetadataKVP)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Get all metadata stored by the game developer for this mod as searchable key value pairs. Successful request will return a [[ModIO.API.ResponseArray]] of [[ModIO.MetadataKVP]].

Metadata can also be stored to [[ModIO.ModProfile.metadataBlob]].

