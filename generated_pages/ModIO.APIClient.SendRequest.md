# [APIClient](ModIO.APIClient).SendRequest

public static void SendRequest(UnityWebRequest webRequest, Action successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| webRequest | The request to send and attach the callback functions to |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

Sends the request and attaches the callbacks to the [UnityWebRequestAsyncOperation](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequestAsyncOperation.html) that is created.

