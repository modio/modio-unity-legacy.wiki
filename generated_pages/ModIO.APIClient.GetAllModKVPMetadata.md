# [APIClient](ModIO.APIClient).GetAllModKVPMetadata

public static void GetAllModKVPMetadata(int modId, [PaginationParameters](ModIO.API.PaginationParameters) pagination, Action\<[ResponseArray](ModIO.API.ResponseArray)\<[MetadataKVP](ModIO.MetadataKVP)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to retrieve metadata KVP for |
| pagination | The pagination parameters to be applied to the request |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches all the KVP metadata for a mod.

Any key-value pair metadata that has been stored with a mod profile will be retrieved by this function. A successful request will return a [ResponseArray](ModIO.API.ResponseArray) of (MetadataKVPs)[[ModIO.MetadataKVP]].

See also: [[ModIO.ModProfile.metadataBlob]]

