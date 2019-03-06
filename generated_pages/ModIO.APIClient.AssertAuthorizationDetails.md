# [APIClient](ModIO.APIClient).AssertAuthorizationDetails

public static bool AssertAuthorizationDetails(bool isUserTokenRequired);

## Parameters

| Name | Description |
| - | - |
| isUserTokenRequired | If true, will assert that that (UserAuthenticationData.instance.token)[ModIO.UserAuthenticationData.token] value is not null or empty. |

## Returns

**bool**: True if all the neccessary authorization details for an API request have been set.

## Description

Asserts that the required authorization data for making API requests is set.

**NOTE:** This function only asserts that the values have been set, but does not check the correctness of those values.

