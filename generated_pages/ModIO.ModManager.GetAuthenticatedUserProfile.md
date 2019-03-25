# [ModManager](ModIO.ModManager).GetAuthenticatedUserProfile

public static void GetAuthenticatedUserProfile(Action\<[UserProfile](ModIO.UserProfile)> onSuccess, Action\<[WebRequestError](ModIO.WebRequestError)> onError);

## Parameters

| Name | Description |
| - | - |
| onSuccess | Action to execute if the request succeeds |
| onError | Action to execute if the request returns an error |

## Description

Fetches and caches the User Profile for the values in UserAuthenticationData.

As with all similar ModManager functions, this checks the cache for the [User Profile](ModIO.UserProfile), for the authenticated user and if not found, fetches it from the server and stores it in the cache. As such, there is the potential for the data returned by this function to be obsolete.

See also: [[ModIO.UserAuthenticationData]], [[ModIO.APIClient.GetAuthenticatedUser]]

