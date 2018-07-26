# [APIClient](ModIO.APIClient).DeleteModTags

public static void DeleteModTags(int modId, [DeleteModTagsParameters](ModIO.API.DeleteModTagsParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Delete tags from a mod's profile. Deleting tags is identical to adding tags except the request method is DELETE instead of POST. Successful request will return 204 No Content.

