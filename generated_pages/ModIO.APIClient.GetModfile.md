# [APIClient](ModIO.APIClient).GetModfile

public static void GetModfile(int modId, int modfileId, Action\<[Modfile](ModIO.Modfile)> successCallback, Action\<[WebRequestError](ModIO.WebRequestError)> errorCallback);

## Parameters

| Name | Description |
| - | - |
| modId |  |
| modfileId |  |
| successCallback |  |
| errorCallback |  |

## Description

Get a file. Successful request will return a single [[ModIO.Modfile]].

If the game requires mod downloads to be initiated via the API, the [[ModIO.ModfileLocator.binaryURL]] returned will contain a verification hash. This hash must be supplied to get the modfile, and will expire at the time contained in [[ModIO.ModfileLocator.dateExpires]]. Saving and reusing the [[ModIO.ModfileLocator.binaryURL]] won't work in this situation given its dynamic nature.

