# [ModManager](ModIO.ModManager).ApplyModEventsToCache

public static void ApplyModEventsToCache(IEnumerable\<[ModEvent](ModIO.ModEvent)> modEvents, Action\<List\<[ModProfile](ModIO.ModProfile)>> profilesAvailableCallback, Action\<List\<[ModProfile](ModIO.ModProfile)>> profilesEditedCallback, Action\<List\<int>> profilesUnavailableCallback, Action\<List\<int>> profilesDeletedCallback, Action\<List\<[ModfileStub](ModIO.ModfileStub)>> profileBuildsUpdatedCallback, Action onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| modEvents |  |
| profilesAvailableCallback |  |
| profilesEditedCallback |  |
| profilesUnavailableCallback |  |
| profilesDeletedCallback |  |
| profileBuildsUpdatedCallback |  |
| onSuccess |  |
| onError |  |
