# [APIClient](ModIO.APIClient).SendSecurityCode

public static void SendSecurityCode(string emailAddress, Action\<[APIMessage](ModIO.APIMessage)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| emailAddress | The user's email address to receive the security code |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Requests a login code be sent to the user's email address.

For further information see the [mod.io filtering documentation](https://docs.mod.io/#authentication).

See also: [[ModIO.APIClient.GetOAuthToken]]

