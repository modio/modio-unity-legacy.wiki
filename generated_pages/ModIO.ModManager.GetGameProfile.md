# [ModManager](ModIO.ModManager).GetGameProfile

public static void GetGameProfile(Action\<[GameProfile](ModIO.GameProfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches the Game Profile (if not already cached).

As with all similar ModManager functions, this checks the cache for the [GameProfile](ModIO.GameProfile) first, and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.CacheClient.LoadGameProfile]], [[ModIO.APIClient.GetGame]]

