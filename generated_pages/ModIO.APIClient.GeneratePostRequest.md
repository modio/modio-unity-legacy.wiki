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

Generates a prefilled [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) for a mod.io API endpoint 'POST' request

