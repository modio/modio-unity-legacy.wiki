# [APIClient](ModIO.APIClient).DeleteModMedia

public static void DeleteModMedia(int modId, [DeleteModMediaParameters](ModIO.API.DeleteModMediaParameters) parameters, Action successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to remove the media from |
| parameters | Media to be removed from the mod |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Deletes mod media from a mod on the mod.io servers.

Deletes images, sketchfab or youtube links from a mod profile as per the values provided. A successful request will return a confirmation [APIMessage](ModIO.APIMessage) with the code 204 No Content.

See also: [docs.mod.io page](https://docs.mod.io/#delete-mod-media)

