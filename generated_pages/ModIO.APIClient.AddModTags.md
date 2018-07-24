# [APIClient](ModIO.APIClient).AddModTags

public static void AddModTags(int modId, [AddModTagsParameters](ModIO.API.AddModTagsParameters) parameters, Action[[APIMessage](ModIO.APIMessage)] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |
## Description

Add tags to a mod's profile. You can only add tags allowed by the parent game, which are listed under [[ModIO.GameProfile.tagCategories]]. Successful request will return an [[ModIO.APIMessage]]. 



