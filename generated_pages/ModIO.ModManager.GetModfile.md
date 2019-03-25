# [ModManager](ModIO.ModManager).GetModfile

public static void GetModfile(int modId, int modfileId, Action\<[Modfile](ModIO.Modfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId | Mod identifier for the modfile |
| modfileId | Identifier for the modfile |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches a Modfile (if not already cached).

As with all similar ModManager functions, this checks the cache for the [Modfile](ModIO.Modfile), and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.APIClient.GetModfile]], [[ModIO.CacheClient.LoadModfile]]

