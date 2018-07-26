# [APIClient](ModIO.APIClient).SendRequest<T>

public static void SendRequest<T>(UnityWebRequest webRequest, Action\<T> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| webRequest | The request to send and attach the callback functions to |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Sends the request and attaches the callbacks to the [UnityWebRequestAsyncOperation](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequestAsyncOperation.html) that is created, and attempts to parse the response.

See also: [[ModIO.APIClient.SendRequest]]

