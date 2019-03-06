# [APIClient](ModIO.APIClient).GenerateRequestDebugString

public static string GenerateRequestDebugString(UnityWebRequest webRequest);

## Parameters

| Name | Description |
| - | - |
| webRequest | UnityWebRequest to output the details for |

## Returns

**string**: The details of the UnityWebRequest in a multi-line format.

## Description

Generates a debug-friendly string of web request details.

Note that this string is multi-line and outputs the endpoint url of the request as well as any recognized request headers.

