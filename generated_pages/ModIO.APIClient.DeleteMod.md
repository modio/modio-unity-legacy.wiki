# [APIClient](ModIO.APIClient).DeleteMod

public static void DeleteMod(int modId, Action[[APIMessage](ModIO.APIMessage)] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| successCallback |  |
| errorCallback |  |
## Description

Delete a mod profile. Successful request will return 204 No Content and create a [[ModIO.ModEvent]] with the type [[ModIO.ModEventType.ModUnavailable]]. 



