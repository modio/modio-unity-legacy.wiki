# [APIClient](ModIO.APIClient).GetAllModKVPMetadata

public static void GetAllModKVPMetadata(int modId, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination, Action\<[RequestPage](ModIO.RequestPage)\<[MetadataKVP](ModIO.MetadataKVP)>> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| pagination |  |
| successCallback |  |
| errorCallback |  |

## Description

Fetches all the KVP metadata for a mod.

