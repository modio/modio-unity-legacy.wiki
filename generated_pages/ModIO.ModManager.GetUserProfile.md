# [ModManager](ModIO.ModManager).GetUserProfile

public static void GetUserProfile(int userId, Action\<[UserProfile](ModIO.UserProfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| userId | Identifier for the user profile |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches a User Profile (if not already cached).

As with all similar ModManager functions, this checks the cache for the [UserProfile](ModIO.UserProfile), and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.APIClient.GetUser]], [[ModIO.CacheClient.LoadUserProfile]]

