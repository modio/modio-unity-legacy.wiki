# [APIClient](ModIO.APIClient).DeleteModComment

public static void DeleteModComment(int modId, int commentId, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod the comment belongs to |
| commentId | Comment to remove |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Submits a delete request for a mod comment.

Successful request will return 204 No Content.

See also: [docs.mod.io page](https://docs.mod.io/#delete-mod-comment)

