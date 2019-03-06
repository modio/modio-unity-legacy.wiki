# [APIClient](ModIO.APIClient).GeneratePostRequest

public static UnityWebRequest GeneratePostRequest(string endpointURL, [StringValueParameter](ModIO.API.StringValueParameter)[] valueFields, [BinaryDataParameter](ModIO.API.BinaryDataParameter)[] dataFields);

## Parameters

| Name | Description |
| - | - |
| endpointURL | Endpoint URL for the request |
| valueFields | The string values to be submitted with the POST request |
| dataFields | The binary data to be submitted with the POST request |

## Returns

**UnityWebRequest**: A [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) initialized with the data for sending the API request

## Description

Generates the object for a mod.io POST request.

The [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) that is created is initialized with the values for a mod.io server endpoint request that requires a user authentication token and can be sent as-is.

