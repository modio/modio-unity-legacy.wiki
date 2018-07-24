# [APIClient](ModIO.APIClient).AddModMedia

public static void AddModMedia(int modId, [AddModMediaParameters](ModIO.API.AddModMediaParameters) parameters, Action[[APIMessage](ModIO.APIMessage)] successCallback, Action[[WebRequestError](ModIO.WebRequestError)] errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |
## Description

This endpoint is very flexible and will add any images posted to the mods gallery regardless of their body name providing they are a valid image. Successful request will return an [[ModIO.APIMessage]]. 



