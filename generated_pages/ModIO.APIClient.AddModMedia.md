# [APIClient](ModIO.APIClient).AddModMedia

public static void AddModMedia(int modId, [AddModMediaParameters](ModIO.API.AddModMediaParameters) parameters, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to add the media to |
| parameters | Media to be added |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits new mod media to the mod.io servers.

A successful request will return a confirmation [APIMessage](ModIO.APIMessage).

See also: [docs.mod.io page](https://docs.mod.io/#add-mod-media)

