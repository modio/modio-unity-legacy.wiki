# [APIClient](ModIO.APIClient).GetOAuthToken

public static void GetOAuthToken(string securityCode, Action\<string> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| securityCode | The security code sent to the user's email address. |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Requests the user's application OAuthToken that matches the single use security code.

For further information see the [mod.io filtering documentation](https://docs.mod.io/#authentication).

See also: [[ModIO.APIClient.SendSecurityCode]]

