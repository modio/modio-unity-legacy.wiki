# [APIClient](ModIO.APIClient).AddModTags

public static void AddModTags(int modId, [AddModTagsParameters](ModIO.API.AddModTagsParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to add tags to |
| parameters | Mod tags to be added |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits new mod tags to the mod.io servers.

The tags added will be matched to the mod tag categories available in the game profile whereby non-allowed tags will produce an error. A successful request will return a confirmation [APIMessage](ModIO.APIMessage).

See also: [docs.mod.io page](https://docs.mod.io/#add-mod-tags)

