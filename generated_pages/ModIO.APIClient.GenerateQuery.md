# [APIClient](ModIO.APIClient).GenerateQuery

public static UnityWebRequest GenerateQuery(string endpointURL, string filterString, [APIPaginationParameters](ModIO.APIPaginationParameters) pagination);

## Parameters

| Name | Description |
| - | - |
| endpointURL | Endpoint URL for the request |
| filterString | Filter string to be appended to the endpoint URL |
| pagination | Pagination data for the request |

## Returns

**UnityWebRequest**: A [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) initialized with the data for sending the API request

## Description

Generates the object for a basic mod.io server request.

The [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) that is created is initialized with the values for a mod.io server endpoint request that does not require a user authentication token and can be sent as-is.

