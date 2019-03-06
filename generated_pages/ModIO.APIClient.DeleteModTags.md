# [APIClient](ModIO.APIClient).DeleteModTags

public static void DeleteModTags(int modId, [DeleteModTagsParameters](ModIO.API.DeleteModTagsParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to remove tags from |
| parameters | Mod tags to be removed |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Removes tags from the given mod.

A successful request will return a confirmation [APIMessage](ModIO.APIMessage) with the code 204 No Content.

See also: [docs.mod.io page](https://docs.mod.io/#delete-mod-tags)

