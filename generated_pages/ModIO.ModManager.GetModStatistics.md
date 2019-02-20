# [ModManager](ModIO.ModManager).GetModStatistics

public static void GetModStatistics(int modId, Action\<[ModStatistics](ModIO.ModStatistics)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| onSuccess |  |
| onError |  |

## Description

Fetches and caches a Mod's Statistics (if not already cached or if expired).

