# [ModManager](ModIO.ModManager).FetchAuthenticatedUserMods

public static void FetchAuthenticatedUserMods(Action\<List\<[ModProfile](ModIO.ModProfile)>> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches all mods associated with the authenticated user.

Primarily wraps [APIClient.GetUserMods](ModIO.APIClient.GetUserMods) providing a convenient interface for fetching all of the mods associated with the authenticated user account, as it automatically fetches each page sequentially until all have been received.

See also: [[ModIO.APIClient.GetUserMods]], [[ModIO.UserAuthenticationData]]

