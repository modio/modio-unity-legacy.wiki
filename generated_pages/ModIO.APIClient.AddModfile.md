# [APIClient](ModIO.APIClient).AddModfile

public static void AddModfile(int modId, [AddModfileParameters](ModIO.API.AddModfileParameters) parameters, Action\<[Modfile](ModIO.Modfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| parameters |  |
| successCallback |  |
| errorCallback |  |

## Description

Upload a file for the corresponding mod. Successful request will return the newly created [[ModIO.Modfile]]. Ensure that the release you are uploading is stable and free from any critical issues. Files are scanned upon upload, any users who upload malicious files will have their accounts closed promptly.

