# [APIClient](ModIO.APIClient).GenerateGetRequest

public static UnityWebRequest GenerateGetRequest(string endpointURL, string filterString, [PaginationParameters](ModIO.API.PaginationParameters) pagination);

## Parameters

| Name | Description |
| - | - |
| endpointURL | Endpoint URL for the request |
| filterString | Filter string to be appended to the endpoint URL |
| pagination | Pagination data for the request |

## Returns

**UnityWebRequest**: A [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) initialized with the data for sending the API request

## Description

Generates a prefilled [UnityWebRequest](https://docs.unity3d.com/2018.2/Documentation/ScriptReference/Networking.UnityWebRequest.html) for a mod.io API endpoint 'GET' request

