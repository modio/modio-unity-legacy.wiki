# [APIClient](ModIO.APIClient).GetModStats

public static void GetModStats(int modId, Action\<[ModStatistics](ModIO.ModStatistics)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId | Mod to fetch statistics for |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the statics for a mod.

Get mod stats for the corresponding mod. Successful request will return the appropriate [ModStatistics](ModIO.ModStatistics).

See also: [docs.mod.io page](https://docs.mod.io/#get-mod-stats)

