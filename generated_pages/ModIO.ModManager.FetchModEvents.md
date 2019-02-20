# [ModManager](ModIO.ModManager).FetchModEvents

public static void FetchModEvents(IEnumerable\<int> modIdFilter, int fromTimeStamp, int untilTimeStamp, Action\<List\<[ModEvent](ModIO.ModEvent)>> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modIdFilter |  |
| fromTimeStamp |  |
| untilTimeStamp |  |
| onSuccess |  |
| onError |  |

## Description

Fetches all mod events for the given mod ids.

