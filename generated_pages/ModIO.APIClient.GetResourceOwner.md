# [APIClient](ModIO.APIClient).GetResourceOwner

public static void GetResourceOwner([APIResourceType](ModIO.APIResourceType) resourceType, int resourceID, Action\<[UserProfile](ModIO.UserProfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| resourceType | The type of resource to query |
| resourceID | Resource to fetch the owner of |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Fetches the owner for a mod resource.

A successful request returns the [UserProfile](ModIO.UserProfile) for the original submitter of a resource. Because the mods and games can be managed by teams of users, and the team endpoints are a more reliable source of information.

See also: [docs.mod.io page](https://docs.mod.io/#get-resource-owner)

