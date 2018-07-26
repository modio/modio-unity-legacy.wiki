# [APIClient](ModIO.APIClient).GetResourceOwner

public static void GetResourceOwner([APIResourceType](ModIO.APIResourceType) resourceType, int resourceID, Action\<[UserProfile](ModIO.UserProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| resourceType |  |
| resourceID |  |
| successCallback |  |
| errorCallback |  |

## Description

Get the user that is the original submitter of a resource. Successful request will return a single [[ModIO.UserProfile]].

Mods and games can be managed by teams of users, for the most accurate information you should use the Team endpoints.

