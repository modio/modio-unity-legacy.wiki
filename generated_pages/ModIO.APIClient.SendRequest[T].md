# [APIClient](ModIO.APIClient).SendRequest<T>

public static void SendRequest<T>(UnityWebRequest webRequest, Action\<T> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| webRequest | Request to send and attach the callback functions to |
| successCallback | Action to execute if the request succeeds |
| errorCallback | Action to execute if the request returns an error |

## Description

A wrapper for sending a web request to mod.io and parsing the result.

Calls [SendWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.SendWebRequest.html) on the [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) and attaches the callbacks to the [UnityWebRequestAsyncOperation](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequestAsyncOperation.html) that is created (via [[ModIO.APIClient.SendRequest]]) and additionally attempts to parse the response from the mod.io server as an object of type T.

