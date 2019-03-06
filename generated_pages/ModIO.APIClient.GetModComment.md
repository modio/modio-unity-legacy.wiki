# [APIClient](ModIO.APIClient).GetModComment

public static void GetModComment(int modId, int commentId, Action\<[ModComment](ModIO.ModComment)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod the comment belongs to |
| commentId | Comment to retrieve |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches a mod comment by id.

See also: [docs.mod.io page](https://docs.mod.io/#get-mod-comment)

